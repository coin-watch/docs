# Catalog endpoints

Reference data only: the exchange adapters this deployment enables and the markets
each one lists. Neither route consumes credits and neither needs authentication.

## `GET /api/v1/exchanges`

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
instead of hard-coding ids. Only venues with live ccxt.pro support and
historical backfill coverage are advertised.

**Errors:** `503 config_error`, `503 gateway_timeout`, `504 gateway_timeout`.

## `GET /api/v1/symbols`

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
