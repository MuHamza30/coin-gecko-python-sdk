# NF Ts Beta

```python
nf_ts_beta_controller = client.nf_ts_beta
```

## Class Name

`NFTsBetaController`

## Methods

* [Nfts-List](../../doc/controllers/nf-ts-beta.md#nfts-list)
* [Nfts-Id](../../doc/controllers/nf-ts-beta.md#nfts-id)
* [Nfts-Contract-Address](../../doc/controllers/nf-ts-beta.md#nfts-contract-address)


# Nfts-List

This endpoint allows you to **query all supported NFTs with ID, contract address, name, asset platform ID and symbol on CoinGecko**

```python
def nfts_list(self,
             order=None,
             per_page=None,
             page=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `order` | [`Order5Enum`](../../doc/models/order-5-enum.md) | Query, Optional | use this to sort the order of responses |
| `per_page` | `int` | Query, Optional | total results per page <br> Valid values: 1...250 |
| `page` | `int` | Query, Optional | page through results |

## Response Type

[`NFTList`](../../doc/models/nft-list.md)

## Example Usage

```python
result = nf_ts_beta_controller.nfts_list()
print(result)
```


# Nfts-Id

This endpoint allows you to **query all the NFT data (name, floor price, 24hr volume ...) based on the NFT collection ID**

```python
def nfts_id(self,
           id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Template, Required | NFTs ID <br> *refers to [`/nfts/list`](/reference/nfts-list). |

## Response Type

[`NFTData`](../../doc/models/nft-data.md)

## Example Usage

```python
id = 'pudgy-penguins'

result = nf_ts_beta_controller.nfts_id(id)
print(result)
```


# Nfts-Contract-Address

This endpoint allows you to **query all the NFT data (name, floor price, 24hr volume ...) based on the NFT collection contract address and respective asset platform**

```python
def nfts_contract_address(self,
                         asset_platform_id,
                         contract_address)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `asset_platform_id` | `str` | Template, Required | asset platform ID <br> *refers to [`/asset_platforms`](/reference/asset-platforms-list) |
| `contract_address` | `str` | Template, Required | the contract address of token |

## Response Type

[`NFTData`](../../doc/models/nft-data.md)

## Example Usage

```python
asset_platform_id = 'ethereum'

contract_address = '0xBd3531dA5CF5857e7CfAA92426877b022e612cf8'

result = nf_ts_beta_controller.nfts_contract_address(
    asset_platform_id,
    contract_address
)
print(result)
```

