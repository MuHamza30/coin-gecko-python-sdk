# Derivatives

```python
derivatives_controller = client.derivatives
```

## Class Name

`DerivativesController`

## Methods

* [Derivatives-Tickers](../../doc/controllers/derivatives.md#derivatives-tickers)
* [Derivatives-Exchanges](../../doc/controllers/derivatives.md#derivatives-exchanges)
* [Derivatives-Exchanges-Id](../../doc/controllers/derivatives.md#derivatives-exchanges-id)
* [Derivatives-Exchanges-List](../../doc/controllers/derivatives.md#derivatives-exchanges-list)


# Derivatives-Tickers

This endpoint allows you to **query all the tickers from derivatives exchanges on CoinGecko**

```python
def derivatives_tickers(self)
```

## Response Type

[`DerivativesTickersList`](../../doc/models/derivatives-tickers-list.md)

## Example Usage

```python
result = derivatives_controller.derivatives_tickers()
print(result)
```


# Derivatives-Exchanges

This endpoint allows you to **query all the derivatives exchanges with related data (ID, name, open interest, ...) on CoinGecko**

```python
def derivatives_exchanges(self,
                         order=None,
                         per_page=None,
                         page=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `order` | [`Order4Enum`](../../doc/models/order-4-enum.md) | Query, Optional | use this to sort the order of responses, default: open_interest_btc_desc |
| `per_page` | `int` | Query, Optional | total results per page |
| `page` | `int` | Query, Optional | page through results, default: 1 |

## Response Type

[`DerivativesExchanges`](../../doc/models/derivatives-exchanges.md)

## Example Usage

```python
result = derivatives_controller.derivatives_exchanges()
print(result)
```


# Derivatives-Exchanges-Id

This endpoint allows you to **query the derivatives exchange’s related data (ID, name, open interest, ...) based on the exchanges’ ID**

```python
def derivatives_exchanges_id(self,
                            id,
                            include_tickers=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Template, Required | derivative exchange ID <br> *refers to [`/derivatives/exchanges/list`](/reference/derivatives-exchanges-list). |
| `include_tickers` | [`IncludeTickersEnum`](../../doc/models/include-tickers-enum.md) | Query, Optional | include tickers data |

## Response Type

[`DerivativesExchangesID`](../../doc/models/derivatives-exchanges-id.md)

## Example Usage

```python
id = 'binance_futures'

result = derivatives_controller.derivatives_exchanges_id(id)
print(result)
```


# Derivatives-Exchanges-List

This endpoint allows you to **query all the derivatives exchanges with ID and name on CoinGecko**

```python
def derivatives_exchanges_list(self)
```

## Response Type

[`DerivativesExchangesList`](../../doc/models/derivatives-exchanges-list.md)

## Example Usage

```python
result = derivatives_controller.derivatives_exchanges_list()
print(result)
```

