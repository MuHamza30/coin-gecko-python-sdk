
# Derivatives Tickers List

## Structure

`DerivativesTickersList`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `market` | `str` | Optional | derivative market name |
| `symbol` | `str` | Optional | derivative ticker symbol |
| `index_id` | `str` | Optional | derivative underlying asset |
| `price` | `str` | Optional | derivative ticker price |
| `price_percentage_change_24_h` | [`float`](../../doc/models/precision-enum.md) | Optional | derivative ticker price percentage change in 24 hours |
| `contract_type` | `str` | Optional | derivative contract type |
| `index` | [`float`](../../doc/models/precision-enum.md) | Optional | derivative underlying asset price |
| `basis` | [`float`](../../doc/models/precision-enum.md) | Optional | difference of derivative price and index price |
| `spread` | [`float`](../../doc/models/precision-enum.md) | Optional | derivative bid ask spread |
| `funding_rate` | [`float`](../../doc/models/precision-enum.md) | Optional | derivative funding rate |
| `open_interest` | [`float`](../../doc/models/precision-enum.md) | Optional | derivative open interest |
| `volume_24_h` | [`float`](../../doc/models/precision-enum.md) | Optional | derivative volume in 24 hours |
| `last_traded_at` | [`float`](../../doc/models/precision-enum.md) | Optional | derivative last updated time |
| `expired_at` | `str` | Optional | - |

## Example (as JSON)

```json
{
  "market": "market4",
  "symbol": "symbol2",
  "index_id": "index_id8",
  "price": "price6",
  "price_percentage_change_24h": 145.4
}
```

