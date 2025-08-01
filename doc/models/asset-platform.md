
# Asset Platform

## Structure

`AssetPlatform`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Optional | asset platform ID |
| `chain_identifier` | [`float`](../../doc/models/precision-enum.md) | Optional | chainlist's chain ID |
| `name` | `str` | Optional | chain name |
| `shortname` | `str` | Optional | chain shortname |
| `native_coin_id` | `str` | Optional | chain native coin ID |
| `image` | [`Image2`](../../doc/models/image-2.md) | Optional | image of the asset platform |

## Example (as JSON)

```json
{
  "id": "id0",
  "chain_identifier": 99.22,
  "name": "name0",
  "shortname": "shortname6",
  "native_coin_id": "native_coin_id8"
}
```

