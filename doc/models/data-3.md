
# Data 3

## Structure

`Data3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `active_cryptocurrencies` | [`float`](../../doc/models/precision-enum.md) | Optional | number of active cryptocurrencies |
| `upcoming_icos` | [`float`](../../doc/models/precision-enum.md) | Optional | number of upcoming icos |
| `ongoing_icos` | [`float`](../../doc/models/precision-enum.md) | Optional | number of ongoing icos |
| `ended_icos` | [`float`](../../doc/models/precision-enum.md) | Optional | number of ended icos |
| `markets` | [`float`](../../doc/models/precision-enum.md) | Optional | number of exchanges |
| `total_market_cap` | [`TotalMarketCap`](../../doc/models/total-market-cap.md) | Optional | cryptocurrencies total market cap |
| `total_volume` | [`TotalVolume2`](../../doc/models/total-volume-2.md) | Optional | cryptocurrencies total volume |
| `market_cap_percentage` | [`MarketCapPercentage`](../../doc/models/market-cap-percentage.md) | Optional | cryptocurrencies market cap percentage |
| `market_cap_change_percentage_24_h_usd` | [`float`](../../doc/models/precision-enum.md) | Optional | cryptocurrencies market cap change percentage in 24 hours in usd |
| `updated_at` | [`float`](../../doc/models/precision-enum.md) | Optional | - |

## Example (as JSON)

```json
{
  "active_cryptocurrencies": 153.76,
  "upcoming_icos": 189.74,
  "ongoing_icos": 100.52,
  "ended_icos": 10.02,
  "markets": 128.96
}
```

