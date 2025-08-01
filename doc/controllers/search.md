# Search

```python
search_controller = client.search
```

## Class Name

`SearchController`


# Search-Data

This endpoint allows you to **search for coins, categories and markets listed on CoinGecko**

```python
def search_data(self,
               query)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `query` | `str` | Query, Required | search query |

## Response Type

[`Search`](../../doc/models/search.md)

## Example Usage

```python
query = 'query0'

result = search_controller.search_data(query)
print(result)
```

