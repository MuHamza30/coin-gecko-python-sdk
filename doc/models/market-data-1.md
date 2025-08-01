
# Market Data 1

coin market data

## Structure

`MarketData1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `current_price` | [`CurrentPrice1`](../../doc/models/current-price-1.md) | Optional | coin current price |
| `market_cap` | [`MarketCap1`](../../doc/models/market-cap-1.md) | Optional | coin market cap |
| `total_volume` | [`TotalVolume1`](../../doc/models/total-volume-1.md) | Optional | coin total volume |

## Example (as JSON)

```json
{
  "current_price": {
    "btc": 92.38,
    "eur": 208.4,
    "usd": 66.46
  },
  "market_cap": {
    "btc": 8.62,
    "eur": 124.64,
    "usd": 238.7
  },
  "total_volume": {
    "btc": 7.04,
    "eur": 123.06,
    "usd": 18.88
  }
}
```

