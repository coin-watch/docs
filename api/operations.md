# Operations

Caches, retry guidance, lag and retention, and the versioning policy for `/api/v1`
and protocol 2.

## Operational notes

### Upstream caches

| Feed | Cache |
| --- | --- |
| Ticker snapshot | 1 s |
| Order book snapshot | 500 ms |
| Trades snapshot | 1 s |
| Symbol catalog | 1 h |

History is read from ClickHouse; there is no per-request exchange call except
the OHLCV fallback and the candle tail reconciliation.

### Retry guidance

- `400` — fix the request; do not retry unchanged.
- `401` — refresh the token or supply an API key; do not loop.
- `402` — top up; do not loop.
- `429` — not emitted by the relay today; honor it if an upstream/proxy adds it.
- `502`/`503`/`504` — retry with exponential backoff (for example 1 s, 2 s,
  4 s, capped at 30 s). The charge is refunded on upstream and gateway errors.
- `queued: true` — poll no faster than every 2 s; a queued response is free.
- `partial: true` — the window edge is clipped; narrow or shift the window.

### Lag and retention

- Order book / L1 history: 1 h lag, 7 d lookback, change-only 1 s samples.
  Stored depth is 50; L1 is derived from the same samples.
- Raw trades: 3 s lag, 14 d retention, `FINAL` deduplicated reads.
- Delta/CVD, footprint, profile: computed from the trade tape, 14 d retention.
  Footprint additionally uses on-demand CHD backfill for uncovered closed hours.
- Live `/ws` book frames are exchange snapshots (10 Hz conflated); history is
  1 s change-only. A history-to-live switch changes resolution; do not expect a
  like-for-like series.

### Symbols and market type

- Binance `swap` maps to `binanceusdm`; `future` maps to `binancecoinm`.
  COIN-M is advertised as a live-only product (`history: false`) because CHD
  publishes no COIN-M venue. Live quotes, trades and books work; historical
  order-book/trade replay does not.
- Binance USD-M (`binanceusdm`) advertises perpetuals (`swap`) and dated
  contracts (`future`). Kraken Futures advertises both perpetuals and dated
  futures. Bybit and OKX advertise spot, perpetual and futures; Bitget and
  Hyperliquid advertise spot and perpetual.
- Exchange ids ending in `usdm`, `coinm`, or `futures` are derivative adapters
  regardless of `type`, except that a product explicitly advertised for that id
  wins (`krakenfutures` + `swap` stays `swap`).
- Spot and derivative symbols can share a base/quote; use the market type and
  the symbol suffix to distinguish them.
- Options and margin accounts are not part of the market-data contract yet.

## Compatibility and versioning

- `/api/v1` is additive. New response fields can appear without notice; clients
  must ignore unknown fields.
- On the unified market-data routes, `since`/`until`/`cursor` select historical
  mode. A legacy live client that used `since` only as a trade filter must drop
  it or move to an explicit historical request.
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
| 2026-12-06 | Narrow the advertised catalog to the eight CryptoHFTData-covered adapters; preserve ccxt settle symbols on live routes |
| 2026-12-05 | Unify REST market data: one endpoint per data type, live/history selected by `since`/`until`; add `delta` and `profile`; `depth=1` adds L1; keep `/history` aliases |
| 2026-12-04 | Complete REST + WebSocket reference; document footprint, trade history, cursor pagination, metering, and auxiliary feeds |
| 2026-11 | Add metered `/api/v1/orderflow/footprint` relay and queued-backfill refunds |
| 2026-11 | Add metered `/api/v1/trades/history` relay |
| 2026-10 | Add metered order-book/L1 history routes |
