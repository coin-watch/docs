# Historical aliases

> Deprecated routing. Use the unified [market data](/docs/api/market-data) endpoints; the routes below remain as migration aliases with their original bodies.

These deprecated routes read the history store, not the exchange. The window
rules below apply to every route on this page.

## Common window rules

| Family | Data lag | Max lookback | `limit` meaning |
| --- | --- | --- | --- |
| Order book / L1 | 1 hour, floored to the hour | 7 days | Samples |
| Trades / footprint | 3 seconds | 14 days | Rows / bars |

The order-book/L1 lag seam is:

```
cutoff = floor((now - 1h) / 1h) * 1h
```

`until` defaults to `cutoff` and is clamped down to it. A window entirely inside
the lag returns `400 data is not available yet`. A `since` older than the
lookback cap returns `400` with a lookback message.

These aliases preserve the ccxt colon form for perpetual symbols
(`BTC/USDT:USDT`) and return the canonical `realtime-ondemand` bodies. The body
is not wrapped in `{ success, data }`. New clients should use the unified
envelope instead.

`queued: true` means an asynchronous backfill was enqueued. Poll the same
request again. `partial: true` means the stored state does not cover the exact
window (or the tape does not reach back that far); the returned rows are still
valid for the covered part.

## `GET /api/v1/orderbook/history`

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `exchange` | string | Yes | — | Adapter id |
| `symbol` | string | Yes | — | Unified symbol; `:` preserved |
| `type` | string | No | inferred from `symbol` | `spot`, `swap`, or `future` |
| `since` | integer | No | `until - limit * 1000` | Epoch ms, inclusive |
| `until` | integer | No | lag cutoff | Epoch ms, inclusive |
| `limit` | integer | No | `1000` | 1..20000 samples |
| `depth` | integer | No | `20` | `20` or `50` levels per side |
| `sample_ms` | integer | No | `1000` | Only `1000` is accepted |

**Response** — `OrderbookHistory`:

```json
{
  "instrument": "binance:BTC/USDT",
  "exchange": "binance",
  "symbol": "BTC/USDT",
  "depth": 20,
  "sample_ms": 1000,
  "source": "cryptohftdata",
  "queued": false,
  "partial": false,
  "data": [
    {
      "ts": 1795012800000,
      "exchange_ts": 1795012799873,
      "seq": 0,
      "bids": [[63149.9, 1.2]],
      "asks": [[63150.1, 0.8]],
      "limit": 20
    }
  ]
}
```

| Field | Type | Notes |
| --- | --- | --- |
| `ts` | number | Sampling bucket start; for a carried sample this is `since` |
| `exchange_ts` | number | Last real exchange event time in the bucket |
| `seq` | number | Venue sequence at the end of the bucket; `0` when unavailable |
| `bids` / `asks` | array | `[price, amount]`, sliced to `depth` |
| `limit` | number | Stored depth for the row |
| `carried` | boolean, optional | `true` for the synthetic prior-state sample |

History is **change-only**: one sample per 1-second bucket in which the book
actually changed. An empty bucket is not a sample. When a prior sample exists
and the bucket at `since` is empty, the route prepends a `carried: true` sample
at `since` so a quiet window still renders. A real row at `since` wins over the
synthetic carry. `carried` uses the last real state before `since`, and `ts` is
`since`.

Stored depth is 50. Requesting `depth=20` slices the stored levels; it does not
change the upstream backfill.

**Errors:** `400 invalid_parameter` for `depth`, `sample_ms`, `limit`, `since`,
`until`, or `type`; `400 data is not available yet`; `400 since is older than
ORDERBOOK_MAX_LOOKBACK_DAYS (7)`; `401`; `402`; `503` with
`{ "error": "history store unavailable" }`.

## `GET /api/v1/ticker/history`

Same parameters and window rules as order-book history.

**Response** — `L1History`:

```json
{
  "instrument": "binance:BTC/USDT",
  "exchange": "binance",
  "symbol": "BTC/USDT",
  "depth": 20,
  "sample_ms": 1000,
  "source": "cryptohftdata",
  "queued": false,
  "partial": false,
  "data": [
    {
      "ts": 1795012800000,
      "exchange_ts": 1795012799873,
      "seq": 0,
      "bid": 63149.9,
      "ask": 63150.1,
      "bid_volume": 1.2,
      "ask_volume": 0.8,
      "mid": 63150,
      "spread": 0.2
    }
  ]
}
```

| Field | Type | Notes |
| --- | --- | --- |
| `bid` / `ask` | number or null | Best prices at the end of the bucket |
| `bid_volume` / `ask_volume` | number or null | Size at the best level |
| `mid` | number or null | `(bid + ask) / 2`, null if either side is missing |
| `spread` | number or null | `ask - bid` |
| `carried` | boolean, optional | Synthetic prior-state sample at `since` |

This route costs **1 credit**, not 3: L1 is derived from the same stored L2
samples.

## `GET /api/v1/trades/history`

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `exchange` | string | Yes | — | Adapter id |
| `symbol` | string | Yes | — | Unified symbol; `:` preserved |
| `type` | string | No | — | `spot`, `swap`, or `future`; accepted and ignored for the query |
| `since` | integer | No | `until - 60s` | Epoch ms, inclusive |
| `until` | integer | No | `now - 3s` | Epoch ms, inclusive; clamped to the lag cutoff |
| `limit` | integer | No | `5000` | 1..20000 rows |
| `order` | string | No | `asc` | `asc` or `desc` |
| `cursor` | string | No | — | Opaque `next_cursor` from a previous page |

Rules:

- `cursor` and `since` cannot be combined.
- `since` must be strictly less than `until`.
- `since` must be within the 14-day retention window.
- `until` is clamped to `now - 3s`; the response echoes the clamped `until`.
- `order=asc` walks from oldest to newest; `order=desc` walks newest to oldest.
  Use `desc` when you want the latest tape.

**Response** — `TradesHistory`:

```json
{
  "instrument": "binance:BTC/USDT",
  "exchange": "binance",
  "symbol": "BTC/USDT",
  "source": "clickhouse",
  "since": 1795012800000,
  "until": 1795012860000,
  "limit": 1000,
  "has_more": true,
  "next_cursor": "MTc5NTAxMjg2MDAwMDozOTI4MTcx",
  "partial": false,
  "queued": false,
  "data": [
    {
      "trade_id": "3928171",
      "exchange_ts": 1795012860000,
      "ts": 1795012860000,
      "price": 63150,
      "amount": 0.01,
      "cost": 631.5,
      "side": "buy",
      "signed_amount": 0.01
    }
  ]
}
```

| Field | Type | Notes |
| --- | --- | --- |
| `since` / `until` | number | Effective range after clamping |
| `limit` | number | Effective row limit |
| `has_more` | boolean | More rows exist in the requested direction |
| `next_cursor` | string or null | Pass as `cursor` to fetch the next page |
| `partial` | boolean | `since` predates retention, or `until` was clamped by the lag cutoff |
| `queued` | boolean | Always `false` today |
| `trade_id` | string | Venue trade id |
| `exchange_ts` / `ts` | number | Exchange trade time and its alias |
| `cost` | number or null | `price * amount`; stored `0` maps to `null` |
| `side` | `buy`, `sell`, or null | Taker side; never guessed |
| `signed_amount` | number | `+amount` for buy, `-amount` for sell, `0` for unknown |

Pagination is keyset-based. To page:

1. request `order=asc` (or `desc`) with a window;
2. if `has_more`, repeat with `cursor=<next_cursor>`;
3. do not send `since` with a cursor.

`partial: true` does not mean the rows are invalid; it means the requested edge
was clipped. The tape is retained for 14 days.

**Errors:** `400 invalid_parameter` for `limit`, `since`, `until`, `type`, or
`order`; `400 invalid_cursor`; `400 cursor and since cannot be combined`; `400
data is not available yet`; `400 since is older than TRADES_MAX_LOOKBACK_DAYS
(14)`; `401`; `402`; `503` with `{ "error": "history store unavailable" }`.

## `GET /api/v1/orderflow/footprint`

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `exchange` | string | Yes | — | Adapter id |
| `symbol` | string | Yes | — | Unified symbol; `:` preserved |
| `timeframe` | string | Yes | — | `1s`, `1m`, `3m`, `5m`, `15m`, `30m`, `1h`, `2h`, `4h`, `6h`, `8h`, `12h`, `1d` |
| `row_size` | number | Yes | — | Positive price span per row, in quote units |
| `type` | string | No | inferred from `symbol` | `spot`, `swap`, or `future`; Binance COIN-M (`BTC/USD:BTC`) resolves to `future` |
| `since` | integer | No | `until - 60s` | Epoch ms |
| `until` | integer | No | `now - 3s` | Epoch ms; clamped to the lag cutoff |
| `limit` | integer | No | `500` | 1..2000 bars |

`1w` and `1M` are rejected for footprint: fixed-epoch alignment is not defined
for them.

**Response** — `FootprintHistory`:

```json
{
  "instrument": "binance:BTC/USDT",
  "exchange": "binance",
  "symbol": "BTC/USDT",
  "timeframe": "1m",
  "row_size": 100,
  "since": 1795012800000,
  "until": 1795012860000,
  "source": "clickhouse",
  "queued": false,
  "partial": false,
  "data": [
    {
      "bar_start": 1795012800000,
      "bar_end": 1795012860000,
      "rows": [
        {
          "price_low": 63100,
          "price_high": 63200,
          "buy": 4.2,
          "sell": 1.7,
          "unknown": 0,
          "buy_count": 18,
          "sell_count": 7
        }
      ],
      "poc": 63150,
      "vah": 63200,
      "val": 63100,
      "buy_volume": 4.2,
      "sell_volume": 1.7,
      "unknown_volume": 0,
      "delta": 2.5,
      "total_volume": 5.9,
      "trades": 25,
      "is_closed": true
    }
  ]
}
```

| Field | Notes |
| --- | --- |
| `bar_start` / `bar_end` | Aligned bar boundaries, epoch ms |
| `rows[].price_low` / `price_high` | Price bucket |
| `rows[].buy` / `sell` | Aggressor-known volume |
| `rows[].unknown` | Volume whose aggressor side was not persisted |
| `rows[].buy_count` / `sell_count` | Trade counts per side |
| `poc` | Midpoint of the max `buy + sell` row, or null |
| `vah` / `val` | 70 % value-area high/low, or null |
| `delta` | `buy_volume - sell_volume` |
| `total_volume` | `buy + sell + unknown` |
| `trades` | Trade count for the bar |
| `is_closed` | `false` for the in-progress bar |

Important semantics:

- `unknown` is **not** part of `buy + sell`, POC, or the value area. Render
  `buy + sell + unknown` as the total.
- Bars are whole aligned candles. The route floors `since` and rounds `until` up
  to bar boundaries, so edge bars may include prints outside the exact
  sub-range. The response returns the effective `since`/`until` after defaults
  and the lag clamp, not necessarily the raw values you sent.
- `partial` is true when `since` reaches before the 14-day retained tape or when
  the closed-hour part of the window is not covered by backfill state.
- `queued` is true while the closed-hour part is uncovered and a backfill was
  enqueued. Poll again. A queued response is **not billed**.
- The window is capped at 100,000 aggregate `(bar, row)` buckets. A larger window
  returns `400 footprint window produces more than 100000 rows; narrow the range
  or increase row_size`.
- Footprint is limited to the retained `market.trades` tape (14 days). On-demand
  CryptoHFTData backfill can materialize closed hours inside that retention;
  older hours cannot be recovered.

**Errors:** `400 invalid_parameter` (missing/invalid `timeframe`, `row_size`,
`limit`, `since`, `until`, or `type`), `400 data is not available yet`, `400` row
cap, `401`, `402`, `503` with `{ "error": "history store unavailable" }`.
