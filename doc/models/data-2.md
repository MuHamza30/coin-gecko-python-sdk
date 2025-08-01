
# Data 2

## Structure

`Data2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `market_cap` | [`float`](../../doc/models/precision-enum.md) | Optional | category market cap |
| `market_cap_btc` | [`float`](../../doc/models/precision-enum.md) | Optional | category market cap in btc |
| `total_volume` | [`float`](../../doc/models/precision-enum.md) | Optional | category total volume |
| `total_volume_btc` | [`float`](../../doc/models/precision-enum.md) | Optional | category total volume in btc |
| `market_cap_change_percentage_24_h` | [`MarketCapChangePercentage24h`](../../doc/models/market-cap-change-percentage-24-h.md) | Optional | category market cap change percentage in 24 hours |
| `sparkline` | `str` | Optional | category sparkline image url |

## Example (as JSON)

```json
{
  "market_cap": 185.84,
  "market_cap_btc": 23.48,
  "total_volume": 16.06,
  "total_volume_btc": 198.68,
  "market_cap_change_percentage_24h": {
    "btc": 91.94,
    "usd": 66.02
  }
}
```

