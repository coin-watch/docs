# CoinWatch Public API

Status: current, 2026-12-04. This is the canonical client-facing reference for
the market-data API. CoinWatch is the only public endpoint: clients never call
the `realtime-ondemand` data plane (`demand.coinwat.ch`) directly.

Contract owners:

- `realtime-ondemand/packages/contracts` owns feed payloads, requirements, and
  WebSocket frames.
- `coinwatch` owns the public relay, authentication, credit metering, and the
  response shapes documented here.

## Contents

1. [Overview](#1-overview)
2. [Base URLs](#2-base-urls)
3. [Authentication](#3-authentication)
4. [Credits and metering](#4-credits-and-metering)
5. [Conventions](#5-conventions)
6. [Errors](#6-errors)
7. [Endpoint index](#7-endpoint-index)
8. [Catalog endpoints](#8-catalog-endpoints)
9. [Live market data](#9-live-market-data)
10. [Historical market data](#10-historical-market-data)
11. [Auxiliary first-party feeds](#11-auxiliary-first-party-feeds)
12. [WebSocket `/ws`](#12-websocket-ws)
13. [WebSocket requirement kinds](#13-websocket-requirement-kinds)
14. [WebSocket payloads](#14-websocket-payloads)
15. [Sequencing, snapshots, and resync](#15-sequencing-snapshots-and-resync)
16. [Heartbeats, leases, and limits](#16-heartbeats-leases-and-limits)
17. [WebSocket `/ws/market-caps`](#17-websocket-ws-market-caps)
18. [Operational notes](#18-operational-notes)
19. [Compatibility and versioning](#19-compatibility-and-versioning)

---

## 1. Overview

CoinWatch exposes two client-facing transports:

| Transport | Path | Use |
| --- | --- | --- |
| REST | `/api/v1/*` | Catalog, live snapshots, historical candles, order-book/L1 history, trade tape, footprint |
| WebSocket | `/ws` | Live multiplexed market data, protocol 2 |
| WebSocket | `/ws/market-caps` | Market-cap snapshot and delta stream |
| REST (first-party) | `/api/market-caps`, `/api/fng`, `/api/newsfeed/articles` | Auxiliary feeds used by FinTer and the dashboard |

REST `/api/v1/*` calls are metered in credits. Catalog routes and the auxiliary
proxies are not metered. WebSocket subscriptions are governed by demand leases,
not per-frame billing; the credit table in this document applies to REST calls.

The browser and native clients use the same origin. CoinWatch injects the
private data-plane key server-side. No client ever receives that key.

## 2. Base URLs

| Environment | REST | WebSocket |
| --- | --- | --- |
| Production | `https://coinwat.ch/api/v1` | `wss://coinwat.ch/ws` |
| Staging | `https://staging.coinwat.ch/api/v1` | `wss://staging.coinwat.ch/ws` |
| Local | `http://localhost:5173/api/v1` | `ws://localhost:5173/ws` |

All paths in this reference are relative to the origin unless stated otherwise.

## 3. Authentication

The `/api/v1/*` routes accept one of these credentials when metering is enabled:

| Client | Credential | How |
| --- | --- | --- |
| Web dashboard | Supabase session cookie | Same-origin requests; the browser sends it automatically |
| Native / CLI | CoinWatch API key | `x-api-key: cw_<32 hex characters>` |
| Native / CLI | Supabase access token | `Authorization: Bearer <access_token>` |

API keys are created from **Account → API keys** in CoinWatch. A key can be
deactivated or given an expiry. Treat a key as a secret: it identifies the
account and consumes that account's credits.

```bash
curl -s \
  -H "x-api-key: $COINWATCH_API_KEY" \
  "https://coinwat.ch/api/v1/ticker?exchange=binance&symbol=BTC%2FUSDT"
```

```bash
curl -s \
  -H "Authorization: Bearer $SUPABASE_ACCESS_TOKEN" \
  "https://coinwat.ch/api/v1/ohlcv?exchange=binance&symbol=BTC%2FUSDT&timeframe=1h&limit=100"
```

Catalog routes (`/api/v1/exchanges`, `/api/v1/symbols`) do not require a
credential and do not consume credits. When metering is disabled on a
deployment, metered routes also work without a credential; do not rely on that
behavior in production.

A missing, expired, inactive, or unknown credential returns `401`:

```json
{ "error": "authentication_required", "message": "A valid login or API key is required" }
```

## 4. Credits and metering

### 4.1 Cost per endpoint

| Endpoint | Credit channel | Cost |
| --- | --- | --- |
| `GET /api/v1/ticker` | `ticker` | 1 |
| `GET /api/v1/ticker/history` | `ticker_history` | 1 |
| `GET /api/v1/orderbook` | `orderbook` | 2 |
| `GET /api/v1/trades` | `trades` | 2 |
| `GET /api/v1/ohlcv` | `ohlcv` | 2 |
| `GET /api/v1/orderbook/history` | `orderbook_history` | 3 |
| `GET /api/v1/trades/history` | `trades_history` | 3 |
| `GET /api/v1/orderflow/footprint` | `footprint_history` | 3 |
| `GET /api/v1/exchanges` | — | 0 |
| `GET /api/v1/symbols` | — | 0 |

### 4.2 Charge deduplication

CoinWatch does not bill every HTTP request:

- **Charge window** — a user is charged at most once per endpoint per 15 seconds.
  For history endpoints the window is per symbol. For live endpoints it is per
  endpoint, so several live symbols requested together are one charge.
- **Response replay** — an identical request (same user, endpoint, and params)
  within the replay window returns the cached response without a new charge.
  Live responses replay for 15 s, history responses for 10 s, and responses with
  `queued: true` or `partial: true` for 2 s so the client can re-poll.
- **In-flight coalescing** — concurrent identical requests share one upstream
  call and one charge.
- **Refunds** — an upstream error (non-2xx) or a gateway/network error refunds
  the charge and clears the charge window. A `queued: true` backfill response is
  refunded and is not billed; polling while a backfill runs stays free.

Deduplication is per user and endpoint, not global. The dedupe maps are
in-memory in each relay instance, so separate Worker isolates or relay instances
do not share them; a request that lands on a different instance may be charged
again. The credit balance itself is shared by the account.

### 4.3 Credit headers

| Header | Meaning |
| --- | --- |
| `X-Credits-Deducted` | Credits charged by this response. Absent on replayed and refunded responses. |
| `X-Credits-Remaining` | Balance after the charge or refund. May be stale on a replayed response. |
| `X-Gateway` | Always `coinwatch` on relayed responses. |

### 4.4 Insufficient credits

`402` response body:

```json
{
  "error": "insufficient_credits",
  "message": "Not enough credits. Please top up your balance.",
  "balance": 0,
  "required": 3
}
```

The same response carries `X-Credits-Remaining` and `X-Credits-Required`.

## 5. Conventions

### 5.1 Exchanges and symbols

- `exchange` is the lowercase adapter id from `GET /api/v1/exchanges`
  (`binance`, `bybit`, `okx`, `kraken`, ...).
- `symbol` is the unified ccxt symbol, for example `BTC/USDT`. Perpetuals use a
  colon suffix, for example `BTC/USDT:USDT`.
- URL-encode `/` in a query string as `%2F`: `symbol=BTC%2FUSDT`.
- Live endpoints normalize `:` to `/` before forwarding. Historical endpoints
  preserve `:` because the history tables key on the ccxt instrument.
- `type` is `spot`, `swap`, or `future`. The default is `spot`, except footprint
  defaults to `swap` when the symbol contains `:`. Exchange ids ending in
  `usdm`, `coinm`, or `futures` resolve to their derivative market regardless of
  `type`.

### 5.2 Time and numbers

- All timestamps are Unix epoch milliseconds in UTC unless a field name says
  otherwise.
- Numeric fields are JSON numbers. A field that the venue does not provide is
  `null`, not `0` or an empty string.
- Price levels are two-element arrays: `[price, amount]`.
- `row_size` is a price span in quote currency (for example `100` means
  $100-wide footprint rows for a USD-quoted pair).

### 5.3 Request and response behavior

- All documented REST routes are `GET` and safe to retry.
- Responses are JSON. `Content-Type: application/json` is set by the relay.
- Relayed GET responses include `Access-Control-Allow-Origin: *`. Browser
  clients should still use same-origin requests; cross-origin cookie auth is not
  supported.
- Unknown response fields must be ignored. New fields can be added without a
  version bump.

## 6. Errors

Errors come from two layers and do not share one body shape. Check the HTTP
status first, then read `error` and `message` defensively.

**Relay-generated errors** use:

```json
{ "error": "invalid_parameter", "message": "depth must be 20 or 50" }
```

| Status | `error` | Meaning |
| --- | --- | --- |
| 400 | `missing_parameter` | A required query parameter is absent or blank |
| 400 | `invalid_parameter` | A parameter failed validation |
| 401 | `authentication_required` | Metering is on and no valid credential was supplied |
| 402 | `insufficient_credits` | Balance is below the endpoint cost |
| 503 | `billing_unavailable` | The credit service is unreachable |
| 503 | `config_error` | The relay or data-plane origin is not configured |
| 503 | `gateway_timeout` | The data plane is unreachable |
| 504 | `gateway_timeout` | The data plane did not answer before the timeout |

**Upstream errors** are passed through with the upstream status. Live endpoints
use the legacy shape:

```json
{ "success": false, "error": "ticker unavailable" }
```

History endpoints use:

```json
{ "error": "data is not available yet" }
```

Typical upstream statuses:

| Status | Meaning |
| --- | --- |
| 400 | Invalid window, unsupported timeframe, missing data for the lag seam, or footprint row cap exceeded |
| 502 | The exchange catalog, ticker, order book, or trade snapshot is unavailable |
| 503 | ClickHouse or the history store is unavailable |

`401` from the data plane is not exposed to clients: CoinWatch injects the
shared key. If you see a data-plane `401` through the relay, the relay is
misconfigured; report it rather than retrying with a different key.

## 7. Endpoint index

| Method | Path | Auth | Credits | Description |
| --- | --- | --- | --- | --- |
| GET | `/api/v1/exchanges` | No | 0 | Enabled exchange adapters |
| GET | `/api/v1/symbols` | No | 0 | Active markets for one exchange |
| GET | `/api/v1/ticker` | Yes | 1 | Last price and 24 h snapshot |
| GET | `/api/v1/orderbook` | Yes | 2 | Top-of-book snapshot |
| GET | `/api/v1/trades` | Yes | 2 | Recent trade tape |
| GET | `/api/v1/ohlcv` | Yes | 2 | Candles from ClickHouse, with exchange fallback |
| GET | `/api/v1/orderbook/history` | Yes | 3 | Change-only L2 history at 1 s |
| GET | `/api/v1/ticker/history` | Yes | 1 | Change-only L1 history at 1 s |
| GET | `/api/v1/trades/history` | Yes | 3 | Raw trade tape, cursor-paginated |
| GET | `/api/v1/orderflow/footprint` | Yes | 3 | Historical footprint bars |
| WS | `/ws` | Relay-injected | — | Live market data, protocol 2 |
| WS | `/ws/market-caps` | No | — | Market-cap snapshot/delta stream |
| GET | `/api/market-caps` | No | 0 | Market-cap snapshot |
| GET | `/api/fng` | No | 0 | Fear & Greed index proxy |
| GET | `/api/newsfeed/articles` | No | 0 | News articles proxy |

## 8. Catalog endpoints

### 8.1 `GET /api/v1/exchanges`

Returns the exchange adapters enabled in the current deployment.

**Parameters:** none.

**Response**

```json
{
  "success": true,
  "exchanges": [
    { "id": "binance", "value": "binance", "label": "Binance" },
    { "id": "bybit", "value": "bybit", "label": "Bybit" }
  ]
}
```

| Field | Type | Notes |
| --- | --- | --- |
| `success` | boolean | Always `true` on success |
| `exchanges[].id` | string | Adapter id to pass as `exchange` |
| `exchanges[].value` | string | Same as `id`; kept for older clients |
| `exchanges[].label` | string | Human-readable name |

The list comes from the data plane's adapter catalog. It is not limited to the
symbols currently streaming; it can change between deployments, so fetch it
instead of hard-coding ids.

**Errors:** `503 config_error`, `503 gateway_timeout`, `504 gateway_timeout`.

### 8.2 `GET /api/v1/symbols`

Returns active markets for one exchange.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `exchange` | string | Yes | — | Lowercase adapter id |
| `type` | string | No | — | Accepted but currently ignored; all active markets are returned |

> `type` is forwarded for compatibility but the producer ignores it. Filter on
> `symbols[].type` if you need spot, swap, or future only.

**Response**

```json
{
  "success": true,
  "symbols": [
    {
      "symbol": "BTC/USDT",
      "base": "BTC",
      "quote": "USDT",
      "type": "spot",
      "active": true,
      "tickSize": 0.01,
      "pricePrecision": 2,
      "amountPrecision": 6
    }
  ]
}
```

| Field | Type | Notes |
| --- | --- | --- |
| `symbol` | string | Pass this as `symbol` |
| `base` / `quote` | string | Unified ccxt currencies |
| `type` | string | `spot`, `swap`, or `future` |
| `active` | boolean | Only active markets are returned |
| `tickSize` | number or null | Price tick when the venue exposes one |
| `pricePrecision` | number or null | Decimal places for price |
| `amountPrecision` | number or null | Decimal places for amount |

The response can be large (thousands of markets) and is cached upstream for one
hour.

**Errors:** `400 missing_parameter` (`exchange`), `502` with
`{ "success": false, "error": "symbol catalog unavailable" }`.

## 9. Live market data

Live routes read the exchange through the data plane's snapshot layer. They are
not a history store; use the history endpoints for older data.

### 9.1 `GET /api/v1/ticker`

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

### 9.2 `GET /api/v1/orderbook`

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

### 9.3 `GET /api/v1/trades`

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
`GET /api/v1/trades/history`.

**Errors:** `400 missing_parameter`, `401`, `402`, `502` with
`{ "success": false, "error": "trades unavailable" }`.

### 9.4 `GET /api/v1/ohlcv`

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

## 10. Historical market data

### 10.0 Common window rules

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

These routes preserve the ccxt colon form for perpetual symbols
(`BTC/USDT:USDT`). They return the canonical `realtime-ondemand` bodies, not the
legacy `/api/v1/orderbook/history` aliases. The body is not wrapped in
`{ success, data }`.

`queued: true` means an asynchronous backfill was enqueued. Poll the same
request again. `partial: true` means the stored state does not cover the exact
window (or the tape does not reach back that far); the returned rows are still
valid for the covered part.

### 10.1 `GET /api/v1/orderbook/history`

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `exchange` | string | Yes | — | Adapter id |
| `symbol` | string | Yes | — | Unified symbol; `:` preserved |
| `type` | string | No | `spot` | `spot`, `swap`, or `future` |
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

### 10.2 `GET /api/v1/ticker/history`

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

### 10.3 `GET /api/v1/trades/history`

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

### 10.4 `GET /api/v1/orderflow/footprint`

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `exchange` | string | Yes | — | Adapter id |
| `symbol` | string | Yes | — | Unified symbol; `:` preserved |
| `timeframe` | string | Yes | — | `1s`, `1m`, `3m`, `5m`, `15m`, `30m`, `1h`, `2h`, `4h`, `6h`, `8h`, `12h`, `1d` |
| `row_size` | number | Yes | — | Positive price span per row, in quote units |
| `type` | string | No | `swap` if symbol has `:`, else `spot` | `spot`, `swap`, or `future` |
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

## 11. Auxiliary first-party feeds

These proxies exist so FinTer and the dashboard do not need to call satellite
services directly. Their field schemas are owned by the upstream services and
may evolve independently of `/api/v1/*`.

> Account, billing, settings, alerts, indicators, layout-preset, and module
> routes under `/api/*` are first-party application APIs. They are not part of
> this public market-data contract and are not documented here.

### 11.1 `GET /api/market-caps`

Proxies `https://cap.coinwat.ch/market-caps`.

| Name | Type | Required | Notes |
| --- | --- | --- | --- |
| `assets` | string | No | Comma-separated asset filter, forwarded verbatim |
| `limit` | integer | No | Forwarded verbatim |
| `offset` | integer | No | Forwarded verbatim |

**Response**

```json
{
  "data": [
    {
      "id": "bitcoin",
      "rank": "1",
      "symbol": "BTC",
      "name": "Bitcoin",
      "marketCapUsd": "1200000000000",
      "priceUsd": "63150.01",
      "volumeUsd24Hr": "28000000000",
      "changePercent24Hr": "0.87"
    }
  ]
}
```

All numeric values are decimal strings, matching the upstream provider. Rank is
also a string. `changePercent24Hr` may be absent.

### 11.2 `GET /api/fng`

Proxies `https://cap.coinwat.ch/fng` (Fear & Greed index, alternative.me
compatible).

| Name | Type | Required | Notes |
| --- | --- | --- | --- |
| `limit` | integer | No | Number of points |
| `format` | string | No | Upstream format selector |
| `date_format` | string | No | Upstream date format selector |

The body is returned verbatim:

```json
{
  "name": "Fear and Greed Index",
  "data": [
    {
      "value": "72",
      "value_classification": "Greed",
      "timestamp": "1795012800",
      "time_until_update": "3600"
    }
  ],
  "metadata": { "error": null }
}
```

### 11.3 `GET /api/newsfeed/articles`

Proxies `https://newsfeed.coinwat.ch/api/articles`. CoinWatch adds the
server-side newsfeed key; the client does not send one.

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `limit` | integer | No | `50` | 1..200 |
| `category` | string | No | — | Upstream category filter |
| `source` | string | No | — | Upstream source filter |
| `query` | string | No | — | Full-text query |
| `before` | number | No | — | `next_cursor` from the previous page |

**Response**

```json
{
  "articles": [
    {
      "id": "abc123",
      "title": "Markets rally as inflation cools",
      "url": "https://example.com/story",
      "source": "Reuters",
      "published_at": "2026-12-04T10:00:00Z",
      "summary": "Short summary",
      "canonical_url": "https://example.com/story",
      "category": "business",
      "priority": 80,
      "ingested_at": "2026-12-04T10:01:00Z",
      "entities": ["inflation"],
      "related_sources": ["AP"]
    }
  ],
  "next_cursor": 1795012860.5
}
```

`next_cursor` is a Unix timestamp in seconds (float). Pass it as `before` to
fetch the next page. `entities` and `related_sources` are arrays; `summary`,
`published_at`, `canonical_url`, and `ingested_at` can be null.

**Errors:** the upstream status is surfaced; the body may be a SvelteKit error
page rather than JSON, so branch on status first.

## 12. WebSocket `/ws`

### 12.1 Connection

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

### 12.2 Protocol 2 handshake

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

### 12.3 Client frames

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

### 12.4 Server frames

| `op` | Fields | Notes |
| --- | --- | --- |
| `hello` | `protocol`, `caps`, `server_ts` | Echo of the negotiated session |
| `ack` | `id`, `feed`, `seq`, `server_ts`, `protocol` | Subscription accepted; snapshot follows |
| `snapshot` | `id`, `feed`, `seq`, `data`, `reset?`, `partial?`, `reason?`, `first_seq?`, `last_seq?`, `server_ts` | Full state or bounded tail |
| `delta` | `feed`, `seq`, `data`, `first_seq?`, `last_seq?`, `server_ts` | Incremental update |
| `status` | `feed`, `seq`, `updated_at`, `server_ts`, `stale` | Freshness only; not market data |
| `error` | `id?`, `code`, `message` | Per-frame or per-session error |
| `pong` | `ts` | Reply to `hb` or `ping` |

### 12.5 Minimal client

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

## 13. WebSocket requirement kinds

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

## 14. WebSocket payloads

Snapshots and deltas carry the producer's message shape. Fields are additive;
ignore unknown fields.

### 14.1 Ticker (`kind: "ticker"`)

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

### 14.2 Trades (`kind: "trades"`)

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

### 14.3 Order book (`kind: "orderbook"`)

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

### 14.4 Candles (`kind: "ohlcv"` or `"candles"`)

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

### 14.5 Stats (`kind: "stats"`)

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

### 14.6 Derived order flow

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

## 15. Sequencing, snapshots, and resync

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

## 16. Heartbeats, leases, and limits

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

## 17. WebSocket `/ws/market-caps`

```
wss://coinwat.ch/ws/market-caps
```

This is a separate relay for `cap.coinwat.ch`. Direct native clients receive a
Cloudflare `403`, so CoinWatch relays the stream. It does not speak the
market-data protocol and has no `hello`/`sub` handshake.

Messages:

```json
{ "type": "snapshot", "data": [ { "id": "bitcoin", "rank": "1", "symbol": "BTC", "name": "Bitcoin", "marketCapUsd": "1200000000000", "priceUsd": "63150.01", "volumeUsd24Hr": "28000000000", "changePercent24Hr": "0.87" } ] }
```

```json
{ "type": "delta", "data": [ { "id": "bitcoin", "priceUsd": "63155.20", "marketCapUsd": "1200000100000" } ] }
```

- `type: "snapshot"` replaces the full list.
- Any other `type` is a delta: merge by `id`; empty string fields mean "no
  change".
- `data` is an array of market-cap assets; numeric fields are decimal strings.
- On connect, expect a snapshot; if the stream fails, fetch
  `GET /api/market-caps` as a fallback and reconnect with backoff.
- The relay does not meter or authenticate the stream.

## 18. Operational notes

### 18.1 Upstream caches

| Feed | Cache |
| --- | --- |
| Ticker snapshot | 1 s |
| Order book snapshot | 500 ms |
| Trades snapshot | 1 s |
| Symbol catalog | 1 h |

History is read from ClickHouse; there is no per-request exchange call except
the OHLCV fallback and the candle tail reconciliation.

### 18.2 Retry guidance

- `400` — fix the request; do not retry unchanged.
- `401` — refresh the token or supply an API key; do not loop.
- `402` — top up; do not loop.
- `429` — not emitted by the relay today; honor it if an upstream/proxy adds it.
- `502`/`503`/`504` — retry with exponential backoff (for example 1 s, 2 s,
  4 s, capped at 30 s). The charge is refunded on upstream and gateway errors.
- `queued: true` — poll no faster than every 2 s; a queued response is free.
- `partial: true` — the window edge is clipped; narrow or shift the window.

### 18.3 Lag and retention

- Order book / L1 history: 1 h lag, 7 d lookback, change-only 1 s samples.
  Stored depth is 50; L1 is derived from the same samples.
- Raw trades: 3 s lag, 14 d retention, `FINAL` deduplicated reads.
- Footprint: 3 s lag, 14 d retention, on-demand CHD backfill for uncovered
  closed hours.
- Live `/ws` book frames are exchange snapshots (10 Hz conflated); history is
  1 s change-only. A history-to-live switch changes resolution; do not expect a
  like-for-like series.

### 18.4 Symbols and market type

- Binance `swap` maps to `binanceusdm`; `future` maps to `binancecoinm`.
- Exchange ids ending in `usdm`, `coinm`, or `futures` are derivative adapters
  regardless of `type`.
- Spot and derivative symbols can share a base/quote; use the market type and
  the symbol suffix to distinguish them.

## 19. Compatibility and versioning

- `/api/v1` is additive. New response fields can appear without notice; clients
  must ignore unknown fields.
- A breaking change requires a new path version (`/api/v2`) or a new WebSocket
  protocol version. Do not silently change field meaning or units.
- WebSocket capabilities are negotiated per session. A server may add a
  capability; clients that do not request it keep the old behavior.
- The relay's public response shapes are consumed by FinTer and the dashboard.
  Treat them as public API when changing the producer.
- The upstream data plane is private. Its paths (`/exchanges`, `/snapshot/*`,
  `/history/*`) are not public and may change without a client version bump.

### Changelog

| Date | Change |
| --- | --- |
| 2026-12-04 | Complete REST + WebSocket reference; document footprint, trade history, cursor pagination, metering, and auxiliary feeds |
| 2026-11 | Add metered `/api/v1/orderflow/footprint` relay and queued-backfill refunds |
| 2026-11 | Add metered `/api/v1/trades/history` relay |
| 2026-10 | Add metered order-book/L1 history routes |
