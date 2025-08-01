
# Derivatives Exchanges

## Structure

`DerivativesExchanges`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `str` | Optional | derivatives exchange name |
| `id` | `str` | Optional | derivatives exchange ID |
| `open_interest_btc` | [`float`](../../doc/models/precision-enum.md) | Optional | derivatives exchange open interest in BTC |
| `trade_volume_24_h_btc` | `str` | Optional | derivatives exchange trade volume in BTC in 24 hours |
| `number_of_perpetual_pairs` | [`float`](../../doc/models/precision-enum.md) | Optional | number of perpetual pairs in the derivatives exchange |
| `number_of_futures_pairs` | [`float`](../../doc/models/precision-enum.md) | Optional | number of futures pairs in the derivatives exchange |
| `image` | `str` | Optional | derivatives exchange image url |
| `year_established` | [`float`](../../doc/models/precision-enum.md) | Optional | derivatives exchange established year |
| `country` | `str` | Optional | derivatives exchange incorporated country |
| `description` | `str` | Optional | derivatives exchange description |
| `url` | `str` | Optional | derivatives exchange website url |

## Example (as JSON)

```json
{
  "name": "name6",
  "id": "id6",
  "open_interest_btc": 122.6,
  "trade_volume_24h_btc": "trade_volume_24h_btc0",
  "number_of_perpetual_pairs": 26.62
}
```

