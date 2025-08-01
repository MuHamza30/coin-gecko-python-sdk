
# NFT Data

## Structure

`NFTData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Optional | NFT collection ID |
| `contract_address` | `str` | Optional | NFT collection contract address |
| `asset_platform_id` | `str` | Optional | NFT collection asset platform ID |
| `name` | `str` | Optional | NFT collection name |
| `symbol` | `str` | Optional | NFT collection symbol |
| `image` | [`Image3`](../../doc/models/image-3.md) | Optional | NFT collection image url |
| `banner_image` | [`BannerImage`](../../doc/models/banner-image.md) | Optional | NFT collection banner image url |
| `description` | `str` | Optional | NFT collection description |
| `native_currency` | `str` | Optional | NFT collection native currency |
| `native_currency_symbol` | `str` | Optional | NFT collection native currency symbol |
| `market_cap_rank` | [`float`](../../doc/models/precision-enum.md) | Optional | coin market cap rank |
| `floor_price` | [`FloorPrice`](../../doc/models/floor-price.md) | Optional | NFT collection floor price |
| `market_cap` | [`MarketCap2`](../../doc/models/market-cap-2.md) | Optional | NFT collection market cap |
| `volume_24_h` | [`Volume24h`](../../doc/models/volume-24-h.md) | Optional | NFT collection volume in 24 hours |
| `floor_price_in_usd_24_h_percentage_change` | [`float`](../../doc/models/precision-enum.md) | Optional | NFT collection floor price in usd 24 hours percentage change |
| `floor_price_24_h_percentage_change` | [`FloorPrice24hPercentageChange`](../../doc/models/floor-price-24-h-percentage-change.md) | Optional | - |
| `market_cap_24_h_percentage_change` | [`MarketCap24hPercentageChange`](../../doc/models/market-cap-24-h-percentage-change.md) | Optional | NFT collection market cap 24 hours percentage change |
| `volume_24_h_percentage_change` | [`Volume24hPercentageChange`](../../doc/models/volume-24-h-percentage-change.md) | Optional | NFT collection volume in 24 hours percentage change |
| `number_of_unique_addresses` | [`float`](../../doc/models/precision-enum.md) | Optional | number of unique address owning the NFTs |
| `number_of_unique_addresses_24_h_percentage_change` | [`float`](../../doc/models/precision-enum.md) | Optional | number of unique address owning the NFTs 24 hours percentage change |
| `volume_in_usd_24_h_percentage_change` | [`float`](../../doc/models/precision-enum.md) | Optional | NFT collection volume in usd 24 hours percentage change |
| `total_supply` | [`float`](../../doc/models/precision-enum.md) | Optional | NFT collection total supply |
| `one_day_sales` | [`float`](../../doc/models/precision-enum.md) | Optional | NFT collection one day sales |
| `one_day_sales_24_h_percentage_change` | [`float`](../../doc/models/precision-enum.md) | Optional | NFT collection one day sales 24 hours percentage change |
| `one_day_average_sale_price` | [`float`](../../doc/models/precision-enum.md) | Optional | NFT collection one day average sale price |
| `one_day_average_sale_price_24_h_percentage_change` | [`float`](../../doc/models/precision-enum.md) | Optional | NFT collection one day average sale price 24 hours percentage change |
| `links` | [`Links1`](../../doc/models/links-1.md) | Optional | NFT collection links |
| `floor_price_7_d_percentage_change` | [`FloorPrice7dPercentageChange`](../../doc/models/floor-price-7-d-percentage-change.md) | Optional | NFT collection floor price 7 days percentage change |
| `floor_price_14_d_percentage_change` | [`FloorPrice14dPercentageChange`](../../doc/models/floor-price-14-d-percentage-change.md) | Optional | NFT collection floor price 14 days percentage change |
| `floor_price_30_d_percentage_change` | [`FloorPrice30dPercentageChange`](../../doc/models/floor-price-30-d-percentage-change.md) | Optional | NFT collection floor price 30 days percentage change |
| `floor_price_60_d_percentage_change` | [`FloorPrice60dPercentageChange`](../../doc/models/floor-price-60-d-percentage-change.md) | Optional | NFT collection floor price 60 days percentage change |
| `floor_price_1_y_percentage_change` | [`FloorPrice1yPercentageChange`](../../doc/models/floor-price-1-y-percentage-change.md) | Optional | NFT collection floor price 1 year percentage change |
| `explorers` | [`List[Explorer]`](../../doc/models/explorer.md) | Optional | NFT collection block explorers links |
| `user_favorites_count` | [`float`](../../doc/models/precision-enum.md) | Optional | NFT collection user favorites count |
| `ath` | [`Ath1`](../../doc/models/ath-1.md) | Optional | NFT collection all time highs |
| `ath_change_percentage` | [`AthChangePercentage1`](../../doc/models/ath-change-percentage-1.md) | Optional | NFT collection all time highs change percentage |
| `ath_date` | [`AthDate1`](../../doc/models/ath-date-1.md) | Optional | NFT collection all time highs date |

## Example (as JSON)

```json
{
  "id": "id0",
  "contract_address": "contract_address4",
  "asset_platform_id": "asset_platform_id2",
  "name": "name0",
  "symbol": "symbol2"
}
```

