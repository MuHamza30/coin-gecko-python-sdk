
# Coins Data Base

## Structure

`CoinsDataBase`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Optional | coin ID |
| `symbol` | `str` | Optional | coin symbol |
| `name` | `str` | Optional | coin name |
| `web_slug` | `str` | Optional | coin web slug |
| `asset_platform_id` | `str` | Optional | coin asset platform ID |
| `platforms` | `Dict[str, str]` | Optional | coin asset platform and contract address |
| `detail_platforms` | `Dict[str, str]` | Optional | detailed coin asset platform and contract address |
| `block_time_in_minutes` | [`float`](../../doc/models/precision-enum.md) | Optional | blockchain block time in minutes |
| `hashing_algorithm` | `str` | Optional | blockchain hashing algorithm |
| `categories` | `List[str]` | Optional | coin categories |
| `preview_listing` | `bool` | Optional | preview listing coin |
| `public_notice` | `str` | Optional | public notice |
| `additional_notices` | `List[str]` | Optional | additional notices |
| `localization` | `Dict[str, str]` | Optional | coin name localization |
| `description` | `Dict[str, str]` | Optional | coin description |
| `links` | [`Links`](../../doc/models/links.md) | Optional | links |
| `image` | [`Image`](../../doc/models/image.md) | Optional | coin image url |
| `country_origin` | `str` | Optional | coin country of origin |
| `genesis_date` | `datetime` | Optional | coin genesis date |
| `sentiment_votes_up_percentage` | [`float`](../../doc/models/precision-enum.md) | Optional | coin sentiment votes up percentage |
| `sentiment_votes_down_percentage` | [`float`](../../doc/models/precision-enum.md) | Optional | coin sentiment votes down percentage |
| `watchlist_portfolio_users` | [`float`](../../doc/models/precision-enum.md) | Optional | number of users watching this coin in portfolio |
| `market_cap_rank` | [`float`](../../doc/models/precision-enum.md) | Optional | coin rank by market cap |
| `market_data` | [`MarketData`](../../doc/models/market-data.md) | Optional | coin market data |
| `community_data` | [`CommunityData`](../../doc/models/community-data.md) | Optional | coin community data |
| `developer_data` | [`DeveloperData`](../../doc/models/developer-data.md) | Optional | coin developer data |
| `status_updates` | `List[str]` | Optional | coin status updates |
| `last_updated` | `datetime` | Optional | coin last updated timestamp |
| `tickers` | [`List[Ticker]`](../../doc/models/ticker.md) | Optional | coin tickers |

## Example (as JSON)

```json
{
  "id": "id0",
  "symbol": "symbol2",
  "name": "name0",
  "web_slug": "web_slug8",
  "asset_platform_id": "asset_platform_id2"
}
```

