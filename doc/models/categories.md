
# Categories

## Structure

`Categories`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Optional | category ID |
| `name` | `str` | Optional | category name |
| `market_cap` | [`float`](../../doc/models/precision-enum.md) | Optional | category market cap |
| `market_cap_change_24_h` | [`float`](../../doc/models/precision-enum.md) | Optional | category market cap change in 24 hours |
| `content` | `str` | Optional | category description |
| `top_3_coins_id` | `List[str]` | Optional | IDs of top 3 coins in the category |
| `top_3_coins` | `List[str]` | Optional | images of top 3 coins in the category |
| `volume_24_h` | [`float`](../../doc/models/precision-enum.md) | Optional | category volume in 24 hours |
| `updated_at` | `str` | Optional | category last updated time |

## Example (as JSON)

```json
{
  "id": "id4",
  "name": "name4",
  "market_cap": 30.16,
  "market_cap_change_24h": 159.28,
  "content": "content8"
}
```

