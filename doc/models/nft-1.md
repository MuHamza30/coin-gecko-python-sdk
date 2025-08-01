
# Nft 1

## Structure

`Nft1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Optional | NFT collection ID |
| `name` | `str` | Optional | NFT collection name |
| `symbol` | `str` | Optional | NFT collection symbol |
| `thumb` | `str` | Optional | NFT collection thumb image url |
| `nft_contract_id` | [`float`](../../doc/models/precision-enum.md) | Optional | - |
| `native_currency_symbol` | `str` | Optional | NFT collection native currency symbol |
| `floor_price_in_native_currency` | [`float`](../../doc/models/precision-enum.md) | Optional | NFT collection floor price in native currency |
| `floor_price_24_h_percentage_change` | [`float`](../../doc/models/precision-enum.md) | Optional | NFT collection floor price 24 hours percentage change |
| `data` | [`Data1`](../../doc/models/data-1.md) | Optional | - |

## Example (as JSON)

```json
{
  "id": "id0",
  "name": "name0",
  "symbol": "symbol8",
  "thumb": "thumb8",
  "nft_contract_id": 180.2
}
```

