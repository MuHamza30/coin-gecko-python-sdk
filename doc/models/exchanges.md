
# Exchanges

## Structure

`Exchanges`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Optional | exchange ID |
| `name` | `str` | Optional | exchange name |
| `year_established` | [`float`](../../doc/models/precision-enum.md) | Optional | exchange established year |
| `country` | `str` | Optional | exchange country |
| `description` | `str` | Optional | exchange description |
| `url` | `str` | Optional | exchange website url |
| `image` | `str` | Optional | exchange image url |
| `has_trading_incentive` | `bool` | Optional | exchange trading incentive |
| `trust_score` | [`float`](../../doc/models/precision-enum.md) | Optional | exchange trust score |
| `trust_score_rank` | [`float`](../../doc/models/precision-enum.md) | Optional | exchange trust score rank |
| `trade_volume_24_h_btc` | [`float`](../../doc/models/precision-enum.md) | Optional | exchange trade volume in BTC in 24 hours |

## Example (as JSON)

```json
{
  "id": "id6",
  "name": "name6",
  "year_established": 14.02,
  "country": "country0",
  "description": "description4"
}
```

