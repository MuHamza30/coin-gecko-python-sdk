
# Company

## Structure

`Company`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `str` | Optional | company name |
| `symbol` | `str` | Optional | company symbol |
| `country` | `str` | Optional | company incorporated country |
| `total_holdings` | [`float`](../../doc/models/precision-enum.md) | Optional | total btc/eth holdings of company |
| `total_entry_value_usd` | [`float`](../../doc/models/precision-enum.md) | Optional | total entry value in usd |
| `total_current_value_usd` | [`float`](../../doc/models/precision-enum.md) | Optional | total current value of btc/eth holdings in usd |
| `percentage_of_total_supply` | [`float`](../../doc/models/precision-enum.md) | Optional | percentage of total btc/eth supply |

## Example (as JSON)

```json
{
  "name": "name2",
  "symbol": "symbol4",
  "country": "country6",
  "total_holdings": 179.52,
  "total_entry_value_usd": 219.38
}
```

