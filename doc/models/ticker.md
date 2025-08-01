
# Ticker

## Structure

`Ticker`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `base` | `str` | Optional | coin ticker base currency |
| `target` | `str` | Optional | coin ticker target currency |
| `market` | [`Market`](../../doc/models/market.md) | Optional | coin ticker exchange |
| `last` | [`float`](../../doc/models/precision-enum.md) | Optional | coin ticker last price |
| `volume` | [`float`](../../doc/models/precision-enum.md) | Optional | coin ticker volume |
| `converted_last` | [`ConvertedLast`](../../doc/models/converted-last.md) | Optional | coin ticker converted last price |
| `converted_volume` | [`ConvertedVolume`](../../doc/models/converted-volume.md) | Optional | coin ticker converted volume |
| `trust_score` | `str` | Optional | coin ticker trust score |
| `bid_ask_spread_percentage` | [`float`](../../doc/models/precision-enum.md) | Optional | coin ticker bid ask spread percentage |
| `timestamp` | `datetime` | Optional | coin ticker timestamp |
| `last_traded_at` | `datetime` | Optional | coin ticker last traded timestamp |
| `last_fetch_at` | `datetime` | Optional | coin ticker last fetch timestamp |
| `is_anomaly` | `bool` | Optional | coin ticker anomaly |
| `is_stale` | `bool` | Optional | coin ticker stale |
| `trade_url` | `str` | Optional | coin ticker trade url |
| `token_info_url` | `str` | Optional | coin ticker token info url |
| `coin_id` | `str` | Optional | coin ticker base currency coin ID |
| `target_coin_id` | `str` | Optional | coin ticker target currency coin ID |

## Example (as JSON)

```json
{
  "base": "base8",
  "target": "target0",
  "market": {
    "name": "name0",
    "identifier": "identifier2",
    "has_trading_incentive": false
  },
  "last": 234.22,
  "volume": 114.08
}
```

