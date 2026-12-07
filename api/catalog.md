# Catalog endpoints

Reference data only: the exchange adapters this deployment enables and the
products each one offers. Neither route consumes credits and neither needs
authentication.

## `GET /api/v1/exchanges`

Returns the exchange adapters enabled in the current deployment and the product
families each adapter serves.

**Parameters:** none.

**Response**

```json
{
  "success": true,
  "exchanges": [
    {
      "id": "binance",
      "value": "binance",
      "label": "Binance",
      "markets": [
        { "type": "spot", "label": "Spot", "history": true },
        { "type": "swap", "label": "USD-M Futures", "history": true },
        { "type": "future", "label": "COIN-M Futures", "history": false }
      ]
    },
    {
      "id": "bybit",
      "value": "bybit",
      "label": "Bybit",
      "markets": [
        { "type": "spot", "label": "Spot", "history": true },
        { "type": "swap", "label": "Perpetual", "history": true },
        { "type": "future", "label": "Futures", "history": true }
      ]
    }
  ]
}
```

| Field | Type | Notes |
| --- | --- | --- |
| `success` | boolean | Always `true` on success |
| `exchanges[].id` | string | Adapter id to pass as `exchange` |
| `exchanges[].value` | string | Same as `id`; kept for older clients |
| `exchanges[].label` | string | Human-readable name |
| `exchanges[].markets[].type` | string | `spot`, `swap`, or `future` |
| `exchanges[].markets[].label` | string | Product label for the selector |
| `exchanges[].markets[].history` | boolean | `false` means live-only; history routes cannot replay it |

The list comes from the data plane's adapter catalog. It is not limited to the
symbols currently streaming; it can change between deployments, so fetch it
instead of hard-coding ids. A single adapter can expose several product
families: Binance serves spot, USD-M futures and COIN-M futures through one
catalog id, and `binanceusdm` also lists dated USD-M contracts. Options and
margin accounts are not part of the market-data contract yet.

`history: false` is deliberate for Binance COIN-M: ccxt.pro streams it, but the
historical order-book/trade source publishes no COIN-M venue. Do not present a
history control for that product.

**Errors:** `503 config_error`, `503 gateway_timeout`, `504 gateway_timeout`.

## `GET /api/v1/symbols`

Returns active markets for one exchange.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `exchange` | string | Yes | — | Lowercase adapter id |
| `type` | string | No | `all` | One advertised product (`spot`, `swap`, `future`) or `all` |

`type` must be one of the products the exchange advertises in `markets`. An
unknown product returns `400 invalid_parameter`. Omitting `type` (or sending
`all`) returns every advertised product, deduplicated by symbol. The response
for a single product only contains symbols of that product family; Binance
COIN-M symbols are stamped `future` even when the underlying ccxt contract is a
perpetual.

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

**Errors:** `400 missing_parameter` (`exchange`), `400 invalid_parameter`
(`type` not advertised for the exchange), `502` with
`{ "success": false, "error": "symbol catalog unavailable" }`.

## Stock and equity products

Several supported venues list tokenized stocks and equity perpetuals inside
their normal `spot`, `swap`, and `future` catalogs. They are not a separate
market type; use the exchange's symbol convention and the market type:

| Exchange | Example symbol | Market type |
| --- | --- | --- |
| `okx` | `XAAPL/USDT` | `spot` |
| `okx` | `AAPL/USDT:USDT` | `swap` |
| `bybit` | `AAPLX/USDT` | `spot` |
| `bybit` | `AAPL/USDT:USDT` | `swap` |
| `binance` | `AAPLB/USDT` | `spot` |
| `binanceusdm` | `TSLA/USDT:USDT` | `swap` |
| `bitget` | `RAAPL/USDT` | `spot` |
| `hyperliquid` | `AAPL/USDC` | `spot` |
| `krakenfutures` | `TSLAX/USD:USD` | `swap` |

These symbols follow the same live ticker, trades, order-book, and OHLCV
routes as any other symbol. The catalog does not yet expose an asset-class
field, so clients must search by the stock ticker; there is no dedicated
`Stocks` filter.

Historical replay is not guaranteed for stock products: the CHD venues cover
crypto instruments, so order-book and footprint history can be partial or
unsupported. Treat stock products as live data unless a specific symbol is
verified against the history store.
