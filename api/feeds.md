# Auxiliary first-party feeds

These proxies exist so FinTer and the dashboard do not need to call satellite
services directly. Their field schemas are owned by the upstream services and
may evolve independently of `/api/v1/*`.

> Account, billing, settings, alerts, indicators, layout-preset, and module
> routes under `/api/*` are first-party application APIs. They are not part of
> this public market-data contract and are not documented here.

## `GET /api/market-caps`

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

## `GET /api/fng`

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

## `GET /api/newsfeed/articles`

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

## Market-cap stream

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
