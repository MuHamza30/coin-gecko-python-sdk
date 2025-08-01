# Categories

```python
categories_controller = client.categories
```

## Class Name

`CategoriesController`

## Methods

* [Coins-Categories-List](../../doc/controllers/categories.md#coins-categories-list)
* [Coins-Categories](../../doc/controllers/categories.md#coins-categories)


# Coins-Categories-List

This endpoint allows you to **query all the coins categories on CoinGecko**

```python
def coins_categories_list(self)
```

## Response Type

[`CategoriesList`](../../doc/models/categories-list.md)

## Example Usage

```python
result = categories_controller.coins_categories_list()
print(result)
```


# Coins-Categories

This endpoint allows you to **query all the coins categories with market data (market cap, volume, ...) on CoinGecko**

```python
def coins_categories(self,
                    order=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `order` | [`Order2Enum`](../../doc/models/order-2-enum.md) | Query, Optional | sort results by field, default: market_cap_desc |

## Response Type

[`Categories`](../../doc/models/categories.md)

## Example Usage

```python
result = categories_controller.coins_categories()
print(result)
```

