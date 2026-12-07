# CoinWatch Public API

Status: current, 2026-12-05. This is the canonical client-facing reference for
the market-data API. CoinWatch is the only public endpoint: clients never call
the `realtime-ondemand` data plane (`demand.coinwat.ch`) directly.

Contract owners:

- `realtime-ondemand/packages/contracts` owns feed payloads, requirements, and
  WebSocket frames.
- `coinwatch` owns the public relay, authentication, credit metering, and the
  response shapes documented here.

## Sections

| Page | Covers |
| --- | --- |
| [Catalog](/docs/api/catalog) | `GET /api/v1/exchanges`, `GET /api/v1/symbols` |
| [Unified market data](/docs/api/market-data) | `trades`, `orderbook` (L1/L2), `delta`, `footprint`, `profile` |
| [Live quotes and candles](/docs/api/live-market-data) | `ticker`, `ohlcv`; order book/trades are unified |
| [Historical aliases](/docs/api/history) | Deprecated `/history` routes |
| [Auxiliary first-party feeds](/docs/api/feeds) | Market caps, Fear & Greed, newsfeed, `/ws/market-caps` |
| [WebSocket protocol](/docs/api/websocket) | `/ws` handshake, frames, requirement kinds, sequencing, leases |
| [WebSocket payloads](/docs/api/websocket-payloads) | Per-kind snapshot and delta shapes |
| [Operations](/docs/api/operations) | Caches, retries, lag, retention, versioning, changelog |

---

## Overview

CoinWatch exposes two client-facing transports:

| Transport | Path | Use |
| --- | --- | --- |
| REST | `/api/v1/*` | Catalog and unified market data: live or historical selected by `since`/`until` |
| WebSocket | `/ws` | Live multiplexed market data, protocol 2 |
| WebSocket | `/ws/market-caps` | Market-cap snapshot and delta stream |
| REST (first-party) | `/api/market-caps`, `/api/fng`, `/api/newsfeed/articles` | Auxiliary feeds used by FinTer and the dashboard |

REST `/api/v1/*` calls are metered in credits. Catalog routes and the auxiliary
proxies are not metered. WebSocket subscriptions are governed by demand leases,
not per-frame billing; the credit table in this document applies to REST calls.

The browser and native clients use the same origin. CoinWatch injects the
private data-plane key server-side. No client ever receives that key.

## Base URLs

| Environment | REST | WebSocket |
| --- | --- | --- |
| Production | `https://coinwat.ch/api/v1` | `wss://coinwat.ch/ws` |
| Staging | `https://staging.coinwat.ch/api/v1` | `wss://staging.coinwat.ch/ws` |
| Local | `http://localhost:5173/api/v1` | `ws://localhost:5173/ws` |

All paths in this reference are relative to the origin unless stated otherwise.

## Authentication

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

## Credits and metering

### Cost per endpoint

| Endpoint | Credit channel | Cost |
| --- | --- | --- |
| `GET /api/v1/ticker` | `ticker` | 1 |
| `GET /api/v1/orderbook` | `orderbook` / `ticker_history` / `orderbook_history` | 2 live; 1 L1 history; 3 L2 history |
| `GET /api/v1/trades` | `trades` / `trades_history` | 2 live; 3 history |
| `GET /api/v1/delta` | `delta` / `delta_history` | 2 live; 3 history |
| `GET /api/v1/footprint` | `footprint` / `footprint_history` | 2 live; 3 history |
| `GET /api/v1/profile` | `profile` / `profile_history` | 2 live; 3 history |
| `GET /api/v1/ohlcv` | `ohlcv` | 2 |
| `GET /api/v1/ticker/history` | `ticker_history` | 1; deprecated alias |
| `GET /api/v1/orderbook/history` | `orderbook_history` | 3; deprecated alias |
| `GET /api/v1/trades/history` | `trades_history` | 3; deprecated alias |
| `GET /api/v1/orderflow/footprint` | `footprint_history` | 3; deprecated alias |
| `GET /api/v1/exchanges` | — | 0 |
| `GET /api/v1/symbols` | — | 0 |

### Charge deduplication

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

### Credit headers

| Header | Meaning |
| --- | --- |
| `X-Credits-Deducted` | Credits charged by this response. Absent on replayed and refunded responses. |
| `X-Credits-Remaining` | Balance after the charge or refund. May be stale on a replayed response. |
| `X-Gateway` | Always `coinwatch` on relayed responses. |

### Insufficient credits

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

## Conventions

### Exchanges and symbols

- `exchange` is the lowercase adapter id from `GET /api/v1/exchanges`
  (`binance`, `bybit`, `okx`, `kraken`, ...).
- `symbol` is the unified ccxt symbol, for example `BTC/USDT`. Perpetuals use a
  colon suffix, for example `BTC/USDT:USDT`.
- URL-encode `/` in a query string as `%2F`: `symbol=BTC%2FUSDT`.
- Live endpoints normalize `:` to `/` before forwarding. Historical endpoints
  preserve `:` because the history tables key on the ccxt instrument.
- `type` is `spot`, `swap`, or `future`. When omitted, it is inferred from the
  symbol: no settle suffix is `spot`, `:USDT`/`:USDC` is `swap`, a dated
  `-YYMMDD` contract is `future`, and Binance `BTC/USD:BTC` (settle equals base)
  is COIN-M `future`. Exchange ids ending in `usdm`, `coinm`, or `futures`
  resolve to their derivative market regardless of `type`.
- `GET /api/v1/exchanges` returns the advertised `markets` for each exchange.
  Use that list instead of hard-coding which products an exchange offers.
  Binance COIN-M is live-only (`history: false`); it is not replayable from the
  historical order-book/trade source. Options and margin accounts are not part
  of the market-data contract yet.

### Time and numbers

- All timestamps are Unix epoch milliseconds in UTC unless a field name says
  otherwise.
- Numeric fields are JSON numbers. A field that the venue does not provide is
  `null`, not `0` or an empty string.
- Price levels are two-element arrays: `[price, amount]`.
- `row_size` is a price span in quote currency (for example `100` means
  $100-wide footprint rows for a USD-quoted pair).

### Request and response behavior

- All documented REST routes are `GET` and safe to retry.
- Responses are JSON. `Content-Type: application/json` is set by the relay.
- Relayed GET responses include `Access-Control-Allow-Origin: *`. Browser
  clients should still use same-origin requests; cross-origin cookie auth is not
  supported.
- Unknown response fields must be ignored. New fields can be added without a
  version bump.

## Errors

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

## Endpoint index

| Method | Path | Auth | Credits | Description |
| --- | --- | --- | --- | --- |
| GET | `/api/v1/exchanges` | No | 0 | Enabled exchange adapters |
| GET | `/api/v1/symbols` | No | 0 | Active markets for one exchange |
| GET | `/api/v1/ticker` | Yes | 1 | Last price and 24 h snapshot |
| GET | `/api/v1/orderbook` | Yes | 2 / 1 / 3 | L1 (`depth=1`) and L2; history when `since`/`until` present; L1 history costs 1 |
| GET | `/api/v1/trades` | Yes | 2 / 3 | Trade tape; history when `since`/`until` present |
| GET | `/api/v1/delta` | Yes | 2 / 3 | Delta/CVD bars; history when `since`/`until` present |
| GET | `/api/v1/footprint` | Yes | 2 / 3 | Footprint bars; history when `since`/`until` present |
| GET | `/api/v1/profile` | Yes | 2 / 3 | Session profile; history when `since`/`until` present |
| GET | `/api/v1/ohlcv` | Yes | 2 | Candles from ClickHouse, with exchange fallback |
| GET | `/api/v1/orderbook/history` | Yes | 3 | Deprecated alias; use `/api/v1/orderbook` |
| GET | `/api/v1/ticker/history` | Yes | 1 | Deprecated alias; L1 via `/api/v1/orderbook?depth=1` |
| GET | `/api/v1/trades/history` | Yes | 3 | Deprecated alias; use `/api/v1/trades` |
| GET | `/api/v1/orderflow/footprint` | Yes | 3 | Deprecated alias; use `/api/v1/footprint` |
| WS | `/ws` | Relay-injected | — | Live market data, protocol 2 |
| WS | `/ws/market-caps` | No | — | Market-cap snapshot/delta stream |
| GET | `/api/market-caps` | No | 0 | Market-cap snapshot |
| GET | `/api/fng` | No | 0 | Fear & Greed index proxy |
| GET | `/api/newsfeed/articles` | No | 0 | News articles proxy |
