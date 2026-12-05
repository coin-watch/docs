# Live market data

> Deprecated routing. Use the unified [market data](/docs/api/market-data) endpoints. The shapes below are the legacy live responses kept for existing clients.

Live routes read the exchange through the data plane's snapshot layer. They are
not a history store; use the history endpoints for older data.

## `GET /api/v1/ticker`

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `exchange` | string | Yes | — | Adapter id |
| `symbol` | string | Yes | — | Unified symbol |
| `type` | string | No | `spot` | `spot`, `swap`, or `future` |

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

## `GET /api/v1/orderbook`

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `exchange` | string | Yes | — | Adapter id |
| `symbol` | string | Yes | — | Unified symbol |
| `limit` | integer | No | `20` | Clamped to 1..500 |
| `type` | string | No | `spot` | `spot`, `swap`, or `future` |

**Response**

```json
{
  "bids": [[63149.9, 1.2], [63149.8, 0.4]],
  "asks": [[63150.1, 0.8], [63150.2, 1.1]],
  "timestamp": 1795012860000
}
```

Levels are `[price, amount]`, best price first. The exchange may return fewer
levels than `limit`; an empty side is `[]`. The upstream snapshot is cached for
500 ms.

**Errors:** `400 missing_parameter`, `401`, `402`, `502` with
`{ "success": false, "error": "orderbook unavailable" }`.

## `GET /api/v1/trades`

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `exchange` | string | Yes | — | Adapter id |
| `symbol` | string | Yes | — | Unified symbol |
| `limit` | integer | No | `60` | Clamped to 1..5000 |
| `since` | integer | No | — | Epoch ms; keep trades at or after this time |
| `type` | string | No | `spot` | `spot`, `swap`, or `future` |

**Response**

```json
{
  "success": true,
  "partial": false,
  "trades": [
    {
      "id": "3928171",
      "timestamp": 1795012860000,
      "symbol": "BTC/USDT",
      "side": "buy",
      "amount": 0.01,
      "price": 63150
    }
  ]
}
```

| Field | Type | Notes |
| --- | --- | --- |
| `id` | string | Exchange trade id, or a synthesized id |
| `timestamp` | number | Exchange trade time, epoch ms |
| `side` | `buy`, `sell`, or null | Taker side; `null` when the venue does not expose it |
| `amount` | number | Base amount |
| `price` | number | Price |
| `partial` | boolean | `true` only when `since` was supplied and the exchange row cap was hit |

`partial` is not a pagination cursor. For older trades use
`GET /api/v1/trades?since=...&until=...`; `/api/v1/trades/history` remains a
deprecated alias.

**Errors:** `400 missing_parameter`, `401`, `402`, `502` with
`{ "success": false, "error": "trades unavailable" }`.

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
