# Unified market data

Status: current, 2026-12-05. These are the canonical `/api/v1/*` market-data
routes. Live and historical data share one endpoint per data type; there is no
separate `/history` path for new clients.

## Selection rule

The presence of `since`, `until`, or `cursor` selects historical mode. Without
any of them the route returns live data.

| Request | Mode | Upstream |
| --- | --- | --- |
| `GET /api/v1/trades?exchange=binance&symbol=BTC%2FUSDT` | live | exchange trade tape |
| `GET /api/v1/trades?...&since=...&until=...` | history | ClickHouse trade tape |
| `GET /api/v1/orderbook?...` | live | exchange book snapshot |
| `GET /api/v1/orderbook?...&since=...` | history | stored order-book/L1 samples |
| `GET /api/v1/delta?...&timeframe=1m` | live | order-flow snapshot |
| `GET /api/v1/delta?...&since=...` | history | ClickHouse trades aggregation |
| `GET /api/v1/footprint?...&timeframe=1m` | live | order-flow snapshot |
| `GET /api/v1/footprint?...&since=...` | history | ClickHouse trades aggregation |
| `GET /api/v1/profile?...` | live | current UTC session |
| `GET /api/v1/profile?...&since=...` | history | ClickHouse trades aggregation |

## Common parameters

| Name | Type | Required | Notes |
| --- | --- | --- | --- |
| `exchange` | string | Yes | Adapter id, lowercased by the relay |
| `symbol` | string | Yes | Unified ccxt symbol; the `:` settle suffix is preserved on live and historical routes |
| `type` | string | No | `spot`, `swap`, or `future`; inferred from `symbol` when omitted, with derivative adapter ids such as `binanceusdm` and `krakenfutures` keeping their fallback |
| `since` | integer | No | Epoch ms, inclusive. Selects historical mode |
| `until` | integer | No | Epoch ms, exclusive. Selects historical mode |
| `limit` | integer | No | Endpoint-specific cap |

`since` and `until` are half-open: `[since, until)`. If only one is supplied,
the other takes its endpoint default. Historical windows obey the retention
limits in [Operations](/docs/api/operations).

## Response envelope

Every route returns the same envelope. `data` is always an array, even for a
live snapshot.

```json
{
  "type": "orderbook",
  "exchange": "binance",
  "symbol": "BTC/USDT",
  "instrument_id": "binance:BTC/USDT",
  "mode": "live",
  "source": "exchange",
  "depth": 1,
  "data": [
    {
      "ts": 1795012860000,
      "exchange_ts": 1795012860000,
      "seq": 0,
      "bids": [[63149.9, 1.2]],
      "asks": [[63150.1, 0.8]],
      "limit": 1,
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
| `type` | string | `trades`, `orderbook`, `delta`, `footprint`, or `profile` |
| `mode` | string | `live` or `history` |
| `source` | string | `exchange`, `redis`, `clickhouse`, or `cryptohftdata` |
| `timeframe` | string | Present for delta/footprint; `session` for profile |
| `depth` | integer | Order book depth: `1`, `20`, or `50` |
| `sample_ms` | integer | Order-book history sampling step; always `1000` |
| `row_size` | number | Footprint only; profile rows are traded-price buckets |
| `queued` | boolean | A backfill was enqueued; poll again |
| `partial` | boolean | The stored window does not cover the full request |
| `since` / `until` | integer | Effective historical window after upstream clamping; absent live |
| `has_more` / `next_cursor` | boolean / string | Trades history pagination |
| `data` | array | Endpoint-specific samples |

## `GET /api/v1/trades`

Live mode returns the recent trade tape. History mode returns the stored tape
with cursor pagination.

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `limit` | integer | No | 60 live / 5000 history | History max 20000 |
| `order` | string | No | `asc` | `asc` or `desc`; history only |
| `cursor` | string | No | — | History only; cannot combine with `since` |

Trade sample: `trade_id`, `ts`, `exchange_ts`, `price`, `amount`, `cost`,
`side` (`buy`, `sell`, or `null`).

## `GET /api/v1/orderbook`

One endpoint covers L1 and L2. `depth=1` returns best bid/ask; `depth=20` or
`50` returns the level arrays. Both carry the same summary fields (`bid`,
`ask`, `bid_volume`, `ask_volume`, `mid`, `spread`).

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `depth` | integer | No | 20 | `1`, `20`, or `50` |
| `sample_ms` | integer | No | 1000 | History only; `1000` is the only value |
| `limit` | integer | No | — | History sample cap, max 20000 |

History samples are change-only: one sample per second bucket in which the book
changed. A `carried: true` sample at `since` is the last known state before the
window.

## `GET /api/v1/delta`

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `timeframe` | string | No | `1m` | Fixed-duration timeframes only; `1w`/`1M` rejected |
| `limit` | integer | No | 500 | Max 2000 bars |

Delta sample: `bar_start`, `bar_end`, `timeframe`, `buy_volume`, `sell_volume`,
`delta`, `cvd`, `vwap`, `trades`, `max_print`, `is_closed`.

Live `cvd` is cumulative from the order-flow process start. Historical `cvd` is
cumulative from the first bar in the response; request the same `since` for a
stable series.

## `GET /api/v1/footprint`

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `timeframe` | string | No | `1m` | Fixed-duration timeframes |
| `rows` | integer | No | 40 | 4..200 target price rows per bar |
| `row_size` | number | No | derived | Explicit price span; overrides `rows` |
| `limit` | integer | No | 500 | Max 2000 bars |

History derives `row_size` from the typical per-bar traded price range when it is
not supplied.
Live snapshots always carry the row size chosen by the order-flow process.

Footprint bar: `bar_start`, `bar_end`, `timeframe`, `rows`, `poc`, `vah`,
`val`, `delta`, `total_volume`, `is_closed`. Each row is `price_low`,
`price_high`, `buy`, `sell`, `unknown`, `buy_count`, `sell_count`. The
envelope's `row_size` is the price span of one row.

## `GET /api/v1/profile`

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `rows` | integer | No | 80 | 4..200 price rows per session |
| `limit` | integer | No | 7 | Max 90 sessions |

Profile session: `window_start`, `window_end`, `rows`, `poc`, `vah`, `val`,
`total_volume`, `is_closed`. Sessions are UTC days. `rows` is capped by the
`rows` parameter: every traded price is one row until the cap is exceeded, then
adjacent prices are collapsed with the same rule as the live profile. There is
no fixed `row_size`; `price_low`/`price_high` give each row's span.

## Live order-flow snapshots

`delta`, `footprint`, and `profile` live responses come from the order-flow
cache, not from a direct exchange call. A live request refreshes the trade-feed
demand lease (45 s), but the first call can still return `404 snapshot
unavailable` while the order-flow process warms up; retry once. Live responses
ignore history-only paging controls (`limit`, and `rows`/`row_size` for
footprint/profile); the snapshot uses the order-flow process configuration.
Default
order-flow timeframes are `1m`, `5m`, `15m`, and `1h`; other timeframes have no
live snapshot. Historical requests are unaffected.

## Credits

| Route | Live | History |
| --- | --- | --- |
| `trades` | 2 | 3 |
| `orderbook` (L2) | 2 | 3 |
| `orderbook?depth=1` (L1) | 2 | 1 |
| `delta` | 2 | 3 |
| `footprint` | 2 | 3 |
| `profile` | 2 | 3 |

## Deprecated aliases

The old split routes remain available during the migration and keep their old
response shapes:

- `GET /api/v1/trades/history`
- `GET /api/v1/orderbook/history`
- `GET /api/v1/ticker/history`
- `GET /api/v1/orderflow/footprint`

New clients must use the unified routes above.
