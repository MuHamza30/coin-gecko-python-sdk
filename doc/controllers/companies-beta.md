# Companies Beta

```python
companies_beta_controller = client.companies_beta
```

## Class Name

`CompaniesBetaController`


# Companies-Public-Treasury

This endpoint allows you **query public companies’ Bitcoin or Ethereum holdings**

```python
def companies_public_treasury(self,
                             coin_id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `coin_id` | [`CoinIdEnum`](../../doc/models/coin-id-enum.md) | Template, Required | coin ID |

## Response Type

[`CompaniesTreasury`](../../doc/models/companies-treasury.md)

## Example Usage

```python
coin_id = CoinIdEnum.BITCOIN

result = companies_beta_controller.companies_public_treasury(coin_id)
print(result)
```

