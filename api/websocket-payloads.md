# WebSocket payloads

Snapshots and deltas carry the producer's message shape. Fields are additive;
ignore unknown fields.

## Ticker (`kind: "ticker"`)

```json
{
  "event_id": "01J...",
  "exchange": "binance",
  "symbol": "BTC/USDT",
  "instrument_id": "binance:BTC/USDT",
  "channel": "ticker",
  "seq": 42,
  "exchange_ts": 1795012860000,
  "recv_ts": 1795012860012,
  "event_time": "2026-12-04T10:01:00.000Z",
  "type": "ticker",
  "last": 63150.01,
  "bid": 63149.9,
  "ask": 63150.1,
  "bid_volume": 1.2,
  "ask_volume": 0.8,
  "open": 63095.26,
  "high": 63185.32,
  "low": 63095.26,
  "close": 63150.01,
  "base_volume": 1284.5,
  "quote_volume": 81123456.2,
  "change": 54.75,
  "percentage": 0.087
}
```

## Trades (`kind: "trades"`)

One trade per delta:

```json
{
  "event_id": "01J...",
  "exchange": "binance",
  "symbol": "BTC/USDT",
  "instrument_id": "binance:BTC/USDT",
  "channel": "trades",
  "seq": 43,
  "exchange_ts": 1795012860000,
  "recv_ts": 1795012860012,
  "event_time": "2026-12-04T10:01:00.000Z",
  "type": "trade",
  "trade_id": "3928171",
  "price": 63150,
  "amount": 0.01,
  "cost": 631.5,
  "side": "buy"
}
```

With `trade_batch`, `delta.data` is an array of these objects and the frame adds
`first_seq`/`last_seq`. The `snapshot` for trades is a bounded tail; merge it by
`trade_id` instead of appending blindly. `partial: true` means the requested
`since`/`limit` could not be fully covered by the bounded buffer.

## Order book (`kind: "orderbook"`)

```json
{
  "event_id": "01J...",
  "exchange": "binance",
  "symbol": "BTC/USDT",
  "instrument_id": "binance:BTC/USDT",
  "channel": "orderbook",
  "seq": 44,
  "exchange_ts": 1795012860000,
  "recv_ts": 1795012860012,
  "event_time": "2026-12-04T10:01:00.000Z",
  "type": "book",
  "bids": [[63149.9, 1.2]],
  "asks": [[63150.1, 0.8]],
  "nonce": 918273,
  "limit": 20
}
```

The snapshot slices `bids`/`asks` to the requested `depth`. Deltas are full
top-N snapshots, not per-level patches: replace the local book.

## Candles (`kind: "ohlcv"` or `"candles"`)

Snapshot `data` is an array; delta `data` is one candle:

```json
{
  "open_time": 1795012800000,
  "timeframe": "1m",
  "open": 63100,
  "high": 63200,
  "low": 63050,
  "close": 63150,
  "volume": 12.4,
  "is_closed": false,
  "source": "exchange"
}
```

`source` is `exchange` for `ohlcv` and `derived` for `candles`. `open_time` is
epoch ms. `is_closed` is false for the bar still forming. Snapshot `reset: true`
means replace the candle series; merge deltas by `open_time`.

## Stats (`kind: "stats"`)

```json
{
  "type": "stats",
  "channel": "ticker",
  "window": "24h",
  "last": 63150.01,
  "high": 63185.32,
  "low": 63095.26,
  "base_volume": 1284.5,
  "quote_volume": 81123456.2,
  "change": 54.75,
  "change_pct": 0.087
}
```

The full frame also carries the `BaseMessage` fields
(`event_id`, `exchange`, `symbol`, `instrument_id`, `seq`, `exchange_ts`,
`recv_ts`, `event_time`).

## Derived order flow

`delta` bars:

```json
{
  "type": "delta",
  "timeframe": "1m",
  "bar_start": 1795012800000,
  "bar_end": 1795012860000,
  "buy_volume": 4.2,
  "sell_volume": 1.7,
  "delta": 2.5,
  "cvd": 18.3,
  "vwap": 63142.1,
  "trades": 25,
  "max_print": 1.1,
  "is_closed": false,
  "source": "derived"
}
```

`footprint` bars:

```json
{
  "type": "footprint",
  "timeframe": "1m",
  "bar_start": 1795012800000,
  "bar_end": 1795012860000,
  "rows": [
    { "price_low": 63100, "price_high": 63200, "buy": 4.2, "sell": 1.7, "buy_count": 18, "sell_count": 7 }
  ],
  "poc": 63150,
  "vah": 63200,
  "val": 63100,
  "delta": 2.5,
  "total_volume": 5.9,
  "row_size": 100,
  "is_closed": false,
  "source": "derived"
}
```

`profile` messages carry `mode`, `window_start`, `window_end`, `rows`, `poc`,
`vah`, `val`, `total_volume`, `is_closed`. `dom` messages carry `limit`,
`best_bid`, `best_ask`, `mid`, `spread`, `bid_depth`, `ask_depth`, `imbalance`,
`wall_bid`, `wall_ask`, `nonce`. `liquidity` messages carry `timeframe`, `mid`,
`limit`, and `rows` of `{ price, quantity, side }`.

Snapshots for `delta` and `footprint` contain the live bar plus the last closed
bar (at most two), ordered by `bar_start`. `profile`, `dom`, and `liquidity`
snapshots contain the latest message or `null`.
