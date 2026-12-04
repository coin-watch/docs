# WebSocket protocol

Protocol 2 over one multiplexed socket. This page covers the handshake, frames,
requirement kinds, sequencing, and leases; per-kind payload shapes are on
[WebSocket payloads](/docs/api/websocket-payloads).

## Connection

```
wss://coinwat.ch/ws
```

- Same-origin relay. The relay injects the private data-plane key; clients do
  not send one and must not call `demand.coinwat.ch` directly.
- Query strings are not forwarded. Capabilities are negotiated in-band with
  `hello`.
- The endpoint requires a WebSocket upgrade. A plain HTTP request receives
  `426 Expected WebSocket upgrade`.
- One socket per tab or application is expected. Multiplex panes over `sub`
  frames.

## Protocol 2 handshake

```jsonc
// client -> server
{ "op": "hello", "protocol": 2, "caps": ["trade_batch", "seq", "status", "strict_side"] }

// server -> client
{ "op": "hello", "protocol": 2, "caps": ["trade_batch", "seq", "status", "strict_side"], "server_ts": 1795012860000 }
```

If the client never sends `hello`, the session stays on protocol 1 and
`trade_batch` and `status` are disabled. Send `hello` first.

| Capability | Effect |
| --- | --- |
| `trade_batch` | Trade deltas may carry an array in `data` with `first_seq`/`last_seq` |
| `seq` | Frames carry monotonic per-feed sequence numbers |
| `status` | The server sends periodic `status` frames for subscribed feeds |
| `strict_side` | The client understands `side: null`; the server never guesses an aggressor |

## Client frames

| `op` | Fields | Notes |
| --- | --- | --- |
| `hello` | `protocol` (1..2, optional), `caps` (string array, optional) | Negotiate protocol and capabilities |
| `sub` | `id` (1..128 chars), `requirement` (object) | Subscribe one pane/feed |
| `unsub` | `id` | Release the feed and its demand lease |
| `resync` | `id` | Re-send a snapshot without dropping the lease |
| `hb` | `ts` (optional) | Refresh demand leases; server replies `pong` |
| `ping` | — | Liveness only; server replies `pong` |

```jsonc
{ "op": "sub", "id": "pane-1", "requirement": { "kind": "ticker", "exchange": "binance", "symbol": "BTC/USDT" } }
{ "op": "sub", "id": "pane-2", "requirement": { "kind": "orderbook", "exchange": "binance", "symbol": "BTC/USDT", "depth": 50 } }
{ "op": "unsub", "id": "pane-1" }
{ "op": "resync", "id": "pane-2" }
{ "op": "hb", "ts": 1795012860000 }
```

## Server frames

| `op` | Fields | Notes |
| --- | --- | --- |
| `hello` | `protocol`, `caps`, `server_ts` | Echo of the negotiated session |
| `ack` | `id`, `feed`, `seq`, `server_ts`, `protocol` | Subscription accepted; snapshot follows |
| `snapshot` | `id`, `feed`, `seq`, `data`, `reset?`, `partial?`, `reason?`, `first_seq?`, `last_seq?`, `server_ts` | Full state or bounded tail |
| `delta` | `feed`, `seq`, `data`, `first_seq?`, `last_seq?`, `server_ts` | Incremental update |
| `status` | `feed`, `seq`, `updated_at`, `server_ts`, `stale` | Freshness only; not market data |
| `error` | `id?`, `code`, `message` | Per-frame or per-session error |
| `pong` | `ts` | Reply to `hb` or `ping` |

## Minimal client

```js
const ws = new WebSocket('wss://coinwat.ch/ws');

ws.addEventListener('open', () => {
  ws.send(JSON.stringify({
    op: 'hello',
    protocol: 2,
    caps: ['trade_batch', 'seq', 'status', 'strict_side']
  }));
  ws.send(JSON.stringify({
    op: 'sub',
    id: 'ticker-1',
    requirement: { kind: 'ticker', exchange: 'binance', symbol: 'BTC/USDT' }
  }));
});

let lastSeq = new Map();
let heartbeat = setInterval(() => {
  if (ws.readyState === WebSocket.OPEN) ws.send(JSON.stringify({ op: 'hb', ts: Date.now() }));
}, 15_000);

ws.addEventListener('message', (event) => {
  const frame = JSON.parse(event.data);
  if (frame.op === 'snapshot' && frame.reset) {
    // replace local state for frame.feed
  }
  if (frame.op === 'snapshot') lastSeq.set(frame.feed, frame.seq);
  if (frame.op === 'delta') {
    const expected = (lastSeq.get(frame.feed) ?? 0) + 1;
    if (frame.seq !== expected) {
      ws.send(JSON.stringify({ op: 'resync', id: 'ticker-1' }));
    }
    lastSeq.set(frame.feed, frame.seq);
  }
  if (frame.op === 'error') console.error(frame.code, frame.message);
});
```

## Requirement kinds

`sub.requirement` is a discriminated union on `kind`.

| `kind` | Required fields | Optional fields (default) | Feed key |
| --- | --- | --- | --- |
| `ticker` | `exchange`, `symbol` | — | `ticker:{exchange}:{symbol}` |
| `trades` | `exchange`, `symbol` | `limit` (100, 1..5000), `since` (epoch ms) | `trades:{exchange}:{symbol}` |
| `orderbook` | `exchange`, `symbol` | `depth` (20; 20 or 50) | `book:{exchange}:{symbol}:{depth}` |
| `ohlcv` | `exchange`, `symbol` | `timeframe` (1m), `lookback` (500, 1..5000) | `ohlcv:{exchange}:{symbol}:{timeframe}` |
| `candles` | `exchange`, `symbol` | `timeframe` (1m), `lookback` (500) | `candles:{exchange}:{symbol}:{timeframe}` |
| `stats` | `exchange`, `symbol` | `window` (24h) | `stats:{exchange}:{symbol}:24h` |
| `delta` | `exchange`, `symbol` | `timeframe` (1m) | `delta:{exchange}:{symbol}:{timeframe}` |
| `footprint` | `exchange`, `symbol` | `timeframe` (1m), `rows` (40, 4..200) | `footprint:{exchange}:{symbol}:{timeframe}` |
| `profile` | `exchange`, `symbol` | `timeframe` (1m), `mode` (session) | `profile:{exchange}:{symbol}` |
| `dom` | `exchange`, `symbol` | `depth` (20; 20 or 50) | `dom:{exchange}:{symbol}:{depth}` |
| `liquidity` | `exchange`, `symbol` | `depth` (20; 20 or 50) | `liquidity:{exchange}:{symbol}:{depth}` |

`candles`, `delta`, `footprint`, `profile`, `dom`, and `liquidity` are derived
feeds. They require the corresponding producer to be running; otherwise the
snapshot is `null` and no deltas arrive. They are not historical APIs.

## Sequencing, snapshots, and resync

- `seq` is monotonic per feed, starting at `0`. A `snapshot` reports the current
  seq; each `delta` increments it by one.
- For a batched trade delta, `seq` is the last sequence in the batch and
  `first_seq`/`last_seq` delimit it. Every trade in the batch is preserved.
- If `delta.seq` is not `previous + 1`, do not apply it. Send
  `{ "op": "resync", "id": "<pane id>" }`; the server replies with a fresh
  `snapshot` (`reason: "resync"`) without dropping the demand lease.
- `snapshot.reset: true` means replace all local state for that feed. It is set
  for ticker, book, candles, stats, and derived feeds. It is omitted for trades
  because a trade snapshot is a tail to merge by `trade_id`.
- `snapshot.reason` is `subscribe`, `cold_start`, or `resync`. `cold_start` with
  `data: null` means the producer has not emitted yet; wait for deltas.
- `snapshot.partial: true` on trades means the bounded buffer could not cover
  the requested `since` or `limit`.
- Reconnect creates a new session. Local `seq` must reset; treat the first
  snapshot as authoritative.

## Heartbeats, leases, and limits

| Item | Value |
| --- | --- |
| Recommended `hb` interval | 15 s |
| Heartbeat timeout | 45 s; server sends `error` (`heartbeat_timeout`) and closes with code `4000` |
| Demand lease TTL | 45 s; refreshed by `hb`, not by `ping` |
| `status` interval | 5 s per subscribed feed (requires `status` cap) |
| Stale threshold | 30 s since the last feed update |
| Max feeds per socket | 16 |
| Max buffered outbound bytes | 1 MiB; protocol-2 sockets close with code `1013` (`slow consumer`) |
| Trade buffer per feed | 10,000 prints |
| Candle buffer per feed | 3,000 candles |
| Derived bars kept | 2 (live + last closed) |
| Trade batch | up to 500 trades or 25 ms |

`status` frames are freshness metadata, not market data:

```json
{ "op": "status", "feed": "ticker:binance:BTC/USDT", "seq": 42, "updated_at": 1795012860000, "server_ts": 1795012861000, "stale": false }
```

Render a stale badge when `stale: true`. A feed that stops updating does not
close the socket; the lease expires 45 s after the last `hb`.

Closing or sending `unsub` releases the feed's demand lease. If no session wants
a feed, the connector unsubscribes upstream after the lease expires.
