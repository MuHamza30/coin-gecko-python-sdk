
# Coin 1

## Structure

`Coin1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Optional | coin ID |
| `coin_id` | [`float`](../../doc/models/precision-enum.md) | Optional | - |
| `name` | `str` | Optional | coin name |
| `symbol` | `str` | Optional | coin symbol |
| `market_cap_rank` | [`float`](../../doc/models/precision-enum.md) | Optional | coin market cap rank |
| `thumb` | `str` | Optional | coin thumb image url |
| `small` | `str` | Optional | coin small image url |
| `large` | `str` | Optional | coin large image url |
| `slug` | `str` | Optional | coin web slug |
| `price_btc` | [`float`](../../doc/models/precision-enum.md) | Optional | coin price in btc |
| `score` | [`float`](../../doc/models/precision-enum.md) | Optional | coin sequence in the list |
| `data` | [`Data`](../../doc/models/data.md) | Optional | - |

## Example (as JSON)

```json
{
  "id": "id2",
  "coin_id": 226.78,
  "name": "name2",
  "symbol": "symbol4",
  "market_cap_rank": 163.22
}
```

