
# Ticker 1

## Structure

`Ticker1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `base` | `str` | Optional | coin ticker base currency |
| `target` | `str` | Optional | coin ticker target currency |
| `market` | [`Market1`](../../doc/models/market-1.md) | Optional | coin ticker exchange |
| `last` | [`float`](../../doc/models/precision-enum.md) | Optional | coin ticker last price |
| `volume` | [`float`](../../doc/models/precision-enum.md) | Optional | coin ticker volume |
| `cost_to_move_up_usd` | [`float`](../../doc/models/precision-enum.md) | Optional | coin ticker cost to move up in usd |
| `cost_to_move_down_usd` | [`float`](../../doc/models/precision-enum.md) | Optional | coin ticker cost to move down in usd |
| `converted_last` | [`ConvertedLast`](../../doc/models/converted-last.md) | Optional | coin ticker converted last price |
| `converted_volume` | [`ConvertedVolume`](../../doc/models/converted-volume.md) | Optional | coin ticker converted volume |
| `trust_score` | `str` | Optional | coin ticker trust score |
| `bid_ask_spread_percentage` | [`float`](../../doc/models/precision-enum.md) | Optional | coin ticker bid ask spread percentage |
| `timestamp` | `str` | Optional | coin ticker timestamp |
| `last_traded_at` | `str` | Optional | coin ticker last traded timestamp |
| `last_fetch_at` | `str` | Optional | coin ticker last fetch timestamp |
| `is_anomaly` | `bool` | Optional | coin ticker anomaly |
| `is_stale` | `bool` | Optional | coin ticker stale |
| `trade_url` | `str` | Optional | coin ticker trade url |
| `token_info_url` | `str` | Optional | coin ticker token info url |
| `coin_id` | `str` | Optional | coin ticker base currency coin ID |
| `target_coin_id` | `str` | Optional | coin ticker target currency coin ID |

## Example (as JSON)

```json
{
  "base": "base6",
  "target": "target2",
  "market": {
    "name": "name0",
    "identifier": "identifier2",
    "has_trading_incentive": false,
    "logo": "logo6"
  },
  "last": 196.0,
  "volume": 195.86
}
```

