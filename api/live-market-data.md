# Live quotes and candles

Ticker and OHLCV still use their live routes. Order book and trades moved to the
unified [market data](/docs/api/market-data) reference and return the documented
envelope in both live and historical modes.

## `GET /api/v1/ticker`

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `exchange` | string | Yes | — | Adapter id |
| `symbol` | string | Yes | — | Unified symbol |
| `type` | string | No | inferred from `symbol` | `spot`, `swap`, or `future` |

**Response** — a `TickerSnapshot` with no wrapper:

```json
{
  "symbol": "BTC/USDT",
  "last": 63150.01,
  "bid": 63149.9,
  "ask": 63150.1,
  "open": 63095.26,
  "high": 63185.32,
  "low": 63095.26,
  "volume": 1284.5,
  "quoteVolume": 81123456.2,
  "change": 54.75,
  "changePercent": 0.087,
  "timestamp": 1795012860000
}
```

| Field | Type | Notes |
| --- | --- | --- |
| `last` | number or null | Last traded price |
| `bid` / `ask` | number or null | Best bid / ask |
| `open` | number or null | 24 h open |
| `high` / `low` | number or null | 24 h range |
| `volume` | number or null | Base volume |
| `quoteVolume` | number or null | Quote volume |
| `change` | number or null | Absolute 24 h change |
| `changePercent` | number or null | Percentage change (`0.087` = 0.087 %, not a fraction) |
| `timestamp` | number | Exchange event time, or receive time if absent |

The upstream ticker snapshot is cached for 1 second.

**Errors:** `400 missing_parameter`, `401`, `402`, `502` with
`{ "success": false, "error": "ticker unavailable" }`.

## Order book and trades

`GET /api/v1/orderbook` and `GET /api/v1/trades` are documented in
[unified market data](/docs/api/market-data). Use `depth=1` for L1, `depth=20`
or `50` for L2, and `since`/`until` for history. Their old raw snapshot shapes
are not returned by these routes anymore.

## `GET /api/v1/ohlcv`

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `exchange` | string | Yes | — | Adapter id |
| `symbol` | string | Yes | — | Unified symbol |
| `timeframe` | string | No | `1m` | `1s`, `1m`, `3m`, `5m`, `15m`, `30m`, `1h`, `2h`, `4h`, `6h`, `8h`, `12h`, `1d`, `1w`, `1M` |
| `limit` | integer | No | `500` | Clamped to 1..5000 |
| `since` | integer | No | — | Epoch ms, inclusive |
| `until` | integer | No | — | Epoch ms, inclusive |
| `source` | string | No | `exchange` | `exchange` or `derived`; a hint for the producer |
| `backfill` | string | No | — | `false` disables async backfill enqueue for this request |

**Response**

```json
{
  "success": true,
  "data": [
    {
      "timestamp": 1795012800000,
      "open": 63100,
      "high": 63200,
      "low": 63050,
      "close": 63150,
      "volume": 12.4
    }
  ]
}
```

`timestamp` is the candle open time. Candles are sorted ascending and the newest
candle may still be open.

The series is deliberately contiguous: when the exchange omitted an interval
with no trades, the producer forward-fills it from the previous close with
`volume: 0`. The legacy response does not expose `filled` or `is_closed`, so a
client cannot distinguish a synthetic candle from a real zero-volume candle.
Do not compute indicators that assume every returned interval traded.

A request for a range the store does not cover can enqueue an asynchronous
backfill. The response is returned immediately; the legacy shape does not
include `queued`, so re-request after a short delay if the tail is incomplete.
`source=derived` reads RisingWave-derived candles; if none exist, the producer
falls back to exchange candles and the response shape is unchanged.

**Errors:** `400 missing_parameter`, `401`, `402`, `502`/`503` with
`{ "success": false, "error": "history unavailable" }`.
