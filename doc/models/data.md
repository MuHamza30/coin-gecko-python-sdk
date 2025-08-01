
# Data

## Structure

`Data`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `price` | [`float`](../../doc/models/precision-enum.md) | Optional | coin price in usd |
| `price_btc` | `str` | Optional | coin price in btc |
| `price_change_percentage_24_h` | [`PriceChangePercentage24h`](../../doc/models/price-change-percentage-24-h.md) | Optional | coin price change percentage in 24 hours |
| `market_cap` | `str` | Optional | coin market cap in usd |
| `market_cap_btc` | `str` | Optional | coin market cap in btc |
| `total_volume` | `str` | Optional | coin total volume in usd |
| `total_volume_btc` | `str` | Optional | coin total volume in btc |
| `sparkline` | `str` | Optional | coin sparkline image url |
| `content` | `str` | Optional | - |

## Example (as JSON)

```json
{
  "price": 171.88,
  "price_btc": "price_btc6",
  "price_change_percentage_24h": {
    "btc": 2.06,
    "usd": 23.86
  },
  "market_cap": "market_cap6",
  "market_cap_btc": "market_cap_btc8"
}
```

