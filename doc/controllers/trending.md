# Trending

```python
trending_controller = client.trending
```

## Class Name

`TrendingController`


# Trending-Search

This endpoint allows you **query trending search coins, NFTs and categories on CoinGecko in the last 24 hours**

```python
def trending_search(self)
```

## Response Type

[`TrendingSearch`](../../doc/models/trending-search.md)

## Example Usage

```python
result = trending_controller.trending_search()
print(result)
```

