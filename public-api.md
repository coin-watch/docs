# Public API contract

Status: current, 2026-12-04.

CoinWatch is the only client-facing API. Browsers and FinTer call
`/api/v1/*` and `/ws` on the CoinWatch origin; they never call the
`realtime-ondemand` data plane (`demand.coinwat.ch`) directly. The full
endpoint-by-endpoint reference lives in
[`api/`](./api/). This file records the
cross-repo contract, ownership, and rollout rules.

## Ownership

| Surface | Owner | Source of truth |
| --- | --- | --- |
| REST `/api/v1/*` relay, auth, credits, error mapping | `coinwatch` | `coinwatch/src/lib/server/gateway.ts`, `coinwatch/src/routes/api/v1/*` |
| Live feed payloads, requirements, WebSocket frames | `realtime-ondemand` | `realtime-ondemand/packages/contracts/src/{messages,requirements,ws}.ts` |
| Historical candles, order book/L1, trades, footprint bodies | `realtime-ondemand` | `realtime-ondemand/packages/contracts/src/history.ts` |
| Market-cap and news proxies | `coinwatch` relays `cap.coinwat.ch` / `newsfeed.coinwat.ch` | Respective service |
| Native client consumption | `FinTer` | `FinTer/src/data/*` |

Any change that alters a field name, unit, default, topic, requirement kind, or
frame shape is a contract change. The producer changes first, then the relay,
then clients.

## Endpoint matrix

| Public route | Upstream | Credits | Auth | Notes |
| --- | --- | --- | --- | --- |
| `GET /api/v1/exchanges` | `GET {api}/api/v1/exchanges` | 0 | No | Adapter catalog |
| `GET /api/v1/symbols` | `GET {api}/api/v1/symbols` | 0 | No | `exchange` required; `type` currently ignored |
| `GET /api/v1/ticker` | `GET {api}/api/v1/ticker` | 1 | Yes | Raw `TickerSnapshot` |
| `GET /api/v1/orderbook` | `GET {api}/api/v1/orderbook` | 2 | Yes | Raw book snapshot |
| `GET /api/v1/trades` | `GET {api}/api/v1/trades` | 2 | Yes | `{ success, trades, partial }` |
| `GET /api/v1/ohlcv` | `GET {api}/api/v1/ohlcv` | 2 | Yes | `{ success, data }`; contiguous candles |
| `GET /api/v1/orderbook/history` | `GET {origin}/history/orderbook` | 3 | Yes | Canonical `OrderbookHistory` |
| `GET /api/v1/ticker/history` | `GET {origin}/history/l1` | 1 | Yes | Canonical `L1History` |
| `GET /api/v1/trades/history` | `GET {origin}/history/trades` | 3 | Yes | Canonical `TradesHistory`, cursor pagination |
| `GET /api/v1/orderflow/footprint` | `GET {origin}/history/footprint` | 3 | Yes | Canonical `FootprintHistory` |
| `WS /ws` | `wss://{data-plane}/ws` | — | Relay-injected key | Protocol 2 |
| `WS /ws/market-caps` | `wss://cap.coinwat.ch/ws` | — | No | Separate snapshot/delta stream |
| `GET /api/market-caps` | `https://cap.coinwat.ch/market-caps` | 0 | No | First-party proxy |
| `GET /api/fng` | `https://cap.coinwat.ch/fng` | 0 | No | First-party proxy |
| `GET /api/newsfeed/articles` | `https://newsfeed.coinwat.ch/api/articles` | 0 | No | Server-side news key |

The relay's upstream URL is `REALTIME_API_URL`; the WebSocket origin is
`REALTIME_WS_URL`; both are server-side. `REALTIME_API_KEY` is the shared
data-plane key and must never be a `PUBLIC_*` variable.

## Authentication and metering

- Browser: Supabase session cookie, same-origin.
- Native: `Authorization: Bearer <supabase access token>` or
  `x-api-key: cw_...` (a CoinWatch account API key).
- Catalog routes are open and free. Metered routes return `401` when metering
  is enabled and no valid credential is present.
- Costs: ticker 1, ticker history 1, orderbook 2, trades 2, ohlcv 2, orderbook
  history 3, trades history 3, footprint history 3.
- Charge dedupe: at most one charge per user per endpoint per 15 s (per symbol
  for history). Identical responses replay for 15 s (live), 10 s (history), or
  2 s when `queued`/`partial`.
- Upstream and gateway errors refund the charge. `queued: true` responses are
  refunded and not billed.
- WS `/ws` is demand-leased, not per-frame billed.

## Invariants that must not regress

1. **One WS protocol.** `/ws` speaks protocol 2 only. There is no
   `?legacy=1` session and no `/ws/v2`. Capabilities are negotiated in-band via
   `hello`.
2. **Demand leases are 45 s.** `hb` refreshes the lease; `ping` does not. A
   session that stops sending `hb` is closed after 45 s with code `4000`.
3. **Heartbeat every 15 s.** Clients should send `hb` every 15 s; the relay
   sends `status` every 5 s to sessions that negotiated `status`.
4. **Serialize once, fan out many.** A feed update is serialized once and sent
   to every subscriber; do not re-serialize per client.
5. **Snapshot on attach.** A new subscription receives `ack` then `snapshot`,
   with `reset: true` for ticker/book/candles/stats/derived feeds.
6. **`seq` gap means resync.** If `delta.seq !== previous + 1`, the client must
   send `{"op":"resync","id":...}` rather than apply the delta.
7. **Trade snapshots are tails.** Merge by `trade_id`; never blind-append.
   Batched trade deltas carry `first_seq`/`last_seq`.
8. **`reset: true` replaces state.** It is omitted for trade snapshots because
   those are bounded tails, not resets.
9. **Historical bodies are canonical.** `/api/v1/orderbook/history` and
   `/api/v1/ticker/history` return `realtime-ondemand` bodies, not the legacy
   `{ success, data }` aliases. Clients must parse the canonical fields.
10. **`queued` / `partial` are honest.** `queued` means "backfill enqueued, poll
    again"; `partial` means "the window edge is clipped or coverage is
    missing". Do not treat either as a complete result.
11. **Symbols preserve `:` in history.** Live endpoints normalize `:` to `/`;
    history endpoints keep the ccxt colon form for perpetuals.

## Rollout rules

1. Add the field/route/requirement in `realtime-ondemand` and update
   `packages/contracts` first. Keep it additive.
2. Add or update the CoinWatch relay (path, validation, credit channel) and
   document it in the relevant `api/` page.
3. Ship the client change only after the relay returns the new shape. Keep old
   clients compatible until the producer and relay are deployed everywhere.
4. Update this file when the public surface, cost, auth, or invariant changes.
5. Verify through CI on `test`; do not treat a local run as the gate. Docker
   smoke paths and visual UI checks stay local and must be reported.

## Verification

- `coinwatch` CI runs the production build on pushes to `test`
  (`.github/workflows/ci.yml`). `pnpm check` and `pnpm lint` are not the gate
  yet.
- Contract tests in `coinwatch/tests/*.test.mjs` cover the gateway parameter
  validation, charge/refund behavior, trade history, and footprint relay.
- `realtime-ondemand` contract tests cover requirements, topics, history
  parsing, and feed-store sequencing.
- WS smoke tests should cover: hello/ack/snapshot ordering, `seq` gap →
  resync, trade batch `first_seq`/`last_seq`, heartbeat timeout close `4000`,
  and `reset` replacement.

## Known gaps

- No OpenAPI document is generated. This reference and the TypeScript contracts
  are the source of truth.
- No per-IP quota is documented; credits and upstream venue limits bound usage.
- The auxiliary proxy schemas are owned by `cap.coinwat.ch` and
  `newsfeed.coinwat.ch`; they are first-party convenience APIs, not part of the
  `/api/v1` versioning promise.
- `/ws` does not meter per frame today. Any future WS metering must be designed
  as a protocol/plan change, not silently added.
- Account/billing routes (`/api/auth/*`, `/api/settings`, `/api/alerts`,
  `/api/indicators`, `/api/subscription`, `/api/credits/*`) are first-party
  application APIs, not part of the public market-data contract documented
  here.
