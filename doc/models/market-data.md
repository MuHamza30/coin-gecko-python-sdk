
# Market Data

coin market data

## Structure

`MarketData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `current_price` | [`CurrentPrice`](../../doc/models/current-price.md) | Optional | coin current price in currency |
| `total_value_locked` | [`float`](../../doc/models/precision-enum.md) | Optional | total value locked |
| `mcap_to_tvl_ratio` | [`float`](../../doc/models/precision-enum.md) | Optional | market cap to total value locked ratio |
| `fdv_to_tvl_ratio` | [`float`](../../doc/models/precision-enum.md) | Optional | fully diluted valuation to total value locked ratio |
| `roi` | [`float`](../../doc/models/precision-enum.md) | Optional | coin return on investment |
| `ath` | [`Ath`](../../doc/models/ath.md) | Optional | coin all time high (ATH) in currency |
| `ath_change_percentage` | [`AthChangePercentage`](../../doc/models/ath-change-percentage.md) | Optional | coin all time high (ATH) change in percentage |
| `ath_date` | [`AthDate`](../../doc/models/ath-date.md) | Optional | coin all time high (ATH) date |
| `atl` | [`Atl`](../../doc/models/atl.md) | Optional | coin all time low (atl) in currency |
| `atl_change_percentage` | [`AtlChangePercentage`](../../doc/models/atl-change-percentage.md) | Optional | coin all time low (atl) change in percentage |
| `atl_date` | [`AtlDate`](../../doc/models/atl-date.md) | Optional | coin all time low (atl) date |
| `market_cap` | [`MarketCap`](../../doc/models/market-cap.md) | Optional | coin market cap in currency |
| `market_cap_rank` | [`float`](../../doc/models/precision-enum.md) | Optional | coin rank by market cap |
| `fully_diluted_valuation` | [`FullyDilutedValuation`](../../doc/models/fully-diluted-valuation.md) | Optional | coin fully diluted valuation (fdv) in currency |
| `market_cap_fdv_ratio` | [`float`](../../doc/models/precision-enum.md) | Optional | market cap to fully diluted valuation ratio |
| `total_volume` | [`TotalVolume`](../../doc/models/total-volume.md) | Optional | coin total trading volume in currency |
| `high_24_h` | [`High24h`](../../doc/models/high-24-h.md) | Optional | coin 24hr price high in currency |
| `low_24_h` | [`Low24h`](../../doc/models/low-24-h.md) | Optional | coin 24hr price low in currency |
| `price_change_24_h` | [`float`](../../doc/models/precision-enum.md) | Optional | coin 24hr price change in currency |
| `price_change_percentage_24_h` | [`float`](../../doc/models/precision-enum.md) | Optional | coin 24hr price change in percentage |
| `price_change_percentage_7_d` | [`float`](../../doc/models/precision-enum.md) | Optional | coin 7d price change in percentage |
| `price_change_percentage_14_d` | [`float`](../../doc/models/precision-enum.md) | Optional | coin 14d price change in percentage |
| `price_change_percentage_30_d` | [`float`](../../doc/models/precision-enum.md) | Optional | coin 30d price change in percentage |
| `price_change_percentage_60_d` | [`float`](../../doc/models/precision-enum.md) | Optional | coin 60d price change in percentage |
| `price_change_percentage_200_d` | [`float`](../../doc/models/precision-enum.md) | Optional | coin 200d price change in percentage |
| `price_change_percentage_1_y` | [`float`](../../doc/models/precision-enum.md) | Optional | coin 1y price change in percentage |
| `market_cap_change_24_h` | [`float`](../../doc/models/precision-enum.md) | Optional | coin 24hr market cap change in currency |
| `market_cap_change_percentage_24_h` | [`float`](../../doc/models/precision-enum.md) | Optional | coin 24hr market cap change in percentage |
| `price_change_percentage_1_h_in_currency` | [`PriceChangePercentage1hInCurrency`](../../doc/models/price-change-percentage-1-h-in-currency.md) | Optional | coin 1h price change in currency |
| `price_change_percentage_24_h_in_currency` | [`PriceChangePercentage24hInCurrency`](../../doc/models/price-change-percentage-24-h-in-currency.md) | Optional | coin 24hr price change in currency |
| `price_change_percentage_7_d_in_currency` | [`PriceChangePercentage7dInCurrency`](../../doc/models/price-change-percentage-7-d-in-currency.md) | Optional | coin 7d price change in currency |
| `price_change_percentage_14_d_in_currency` | [`PriceChangePercentage14dInCurrency`](../../doc/models/price-change-percentage-14-d-in-currency.md) | Optional | coin 14d price change in currency |
| `price_change_percentage_30_d_in_currency` | [`PriceChangePercentage30dInCurrency`](../../doc/models/price-change-percentage-30-d-in-currency.md) | Optional | coin 30d price change in currency |
| `price_change_percentage_60_d_in_currency` | [`PriceChangePercentage60dInCurrency`](../../doc/models/price-change-percentage-60-d-in-currency.md) | Optional | coin 60d price change in currency |
| `price_change_percentage_200_d_in_currency` | [`PriceChangePercentage200dInCurrency`](../../doc/models/price-change-percentage-200-d-in-currency.md) | Optional | coin 200d price change in currency |
| `price_change_percentage_1_y_in_currency` | [`PriceChangePercentage1yInCurrency`](../../doc/models/price-change-percentage-1-y-in-currency.md) | Optional | coin 1y price change in currency |
| `market_cap_change_24_h_in_currency` | [`MarketCapChange24hInCurrency`](../../doc/models/market-cap-change-24-h-in-currency.md) | Optional | coin 24hr market cap change in currency |
| `market_cap_change_percentage_24_h_in_currency` | [`MarketCapChangePercentage24hInCurrency`](../../doc/models/market-cap-change-percentage-24-h-in-currency.md) | Optional | coin 24hr market cap change in percentage |
| `total_supply` | [`float`](../../doc/models/precision-enum.md) | Optional | coin total supply |
| `max_supply` | [`float`](../../doc/models/precision-enum.md) | Optional | coin max supply |
| `circulating_supply` | [`float`](../../doc/models/precision-enum.md) | Optional | coin circulating supply |
| `last_updated` | `datetime` | Optional | coin market data last updated timestamp |

## Example (as JSON)

```json
{
  "current_price": {
    "btc": 92.38,
    "eur": 208.4,
    "usd": 66.46
  },
  "total_value_locked": 93.72,
  "mcap_to_tvl_ratio": 192.88,
  "fdv_to_tvl_ratio": 159.98,
  "roi": 214.72
}
```

