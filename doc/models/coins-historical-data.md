
# Coins Historical Data

## Structure

`CoinsHistoricalData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Optional | coin ID |
| `symbol` | `str` | Optional | coin symbol |
| `name` | `str` | Optional | coin name |
| `localization` | `Dict[str, str]` | Optional | coin localization |
| `image` | [`Image1`](../../doc/models/image-1.md) | Optional | coin image url |
| `market_data` | [`MarketData1`](../../doc/models/market-data-1.md) | Optional | coin market data |
| `community_data` | [`CommunityData1`](../../doc/models/community-data-1.md) | Optional | coin community data |
| `developer_data` | [`DeveloperData1`](../../doc/models/developer-data-1.md) | Optional | coin developer data |
| `public_interest_stats` | [`PublicInterestStats`](../../doc/models/public-interest-stats.md) | Optional | coin public interest stats |

## Example (as JSON)

```json
{
  "id": "id4",
  "symbol": "symbol6",
  "name": "name4",
  "localization": {
    "key0": "localization6",
    "key1": "localization7",
    "key2": "localization8"
  },
  "image": {
    "thumb": "thumb4",
    "small": "small0"
  }
}
```

