
# Coins Markets

## Structure

`CoinsMarkets`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Optional | coin ID |
| `symbol` | `str` | Optional | coin symbol |
| `name` | `str` | Optional | coin name |
| `image` | `str` | Optional | coin image url |
| `current_price` | [`float`](../../doc/models/precision-enum.md) | Optional | coin current price in currency |
| `market_cap` | [`float`](../../doc/models/precision-enum.md) | Optional | coin market cap in currency |
| `market_cap_rank` | [`float`](../../doc/models/precision-enum.md) | Optional | coin rank by market cap |
| `fully_diluted_valuation` | [`float`](../../doc/models/precision-enum.md) | Optional | coin fully diluted valuation (fdv) in currency |
| `total_volume` | [`float`](../../doc/models/precision-enum.md) | Optional | coin total trading volume in currency |
| `high_24_h` | [`float`](../../doc/models/precision-enum.md) | Optional | coin 24hr price high in currency |
| `low_24_h` | [`float`](../../doc/models/precision-enum.md) | Optional | coin 24hr price low in currency |
| `price_change_24_h` | [`float`](../../doc/models/precision-enum.md) | Optional | coin 24hr price change in currency |
| `price_change_percentage_24_h` | [`float`](../../doc/models/precision-enum.md) | Optional | coin 24hr price change in percentage |
| `market_cap_change_24_h` | [`float`](../../doc/models/precision-enum.md) | Optional | coin 24hr market cap change in currency |
| `market_cap_change_percentage_24_h` | [`float`](../../doc/models/precision-enum.md) | Optional | coin 24hr market cap change in percentage |
| `circulating_supply` | [`float`](../../doc/models/precision-enum.md) | Optional | coin circulating supply |
| `total_supply` | [`float`](../../doc/models/precision-enum.md) | Optional | coin total supply |
| `max_supply` | [`float`](../../doc/models/precision-enum.md) | Optional | coin max supply |
| `ath` | [`float`](../../doc/models/precision-enum.md) | Optional | coin all time high (ATH) in currency |
| `ath_change_percentage` | [`float`](../../doc/models/precision-enum.md) | Optional | coin all time high (ATH) change in percentage |
| `ath_date` | `datetime` | Optional | coin all time high (ATH) date |
| `atl` | [`float`](../../doc/models/precision-enum.md) | Optional | coin all time low (atl) in currency |
| `atl_change_percentage` | [`float`](../../doc/models/precision-enum.md) | Optional | coin all time low (atl) change in percentage |
| `atl_date` | `datetime` | Optional | coin all time low (atl) date |
| `roi` | `str` | Optional | - |
| `last_updated` | `datetime` | Optional | coin last updated timestamp |

## Example (as JSON)

```json
{
  "id": "id4",
  "symbol": "symbol6",
  "name": "name4",
  "image": "image2",
  "current_price": 139.5
}
```

