# Exchange Rates

```python
exchange_rates_controller = client.exchange_rates
```

## Class Name

`ExchangeRatesController`


# Exchange-Rates

This endpoint allows you to **query BTC exchange rates with other currencies**

```python
def exchange_rates(self)
```

## Response Type

[`ExchangeRates`](../../doc/models/exchange-rates.md)

## Example Usage

```python
result = exchange_rates_controller.exchange_rates()
print(result)
```

