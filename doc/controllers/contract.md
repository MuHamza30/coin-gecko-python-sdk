# Contract

```python
contract_controller = client.contract
```

## Class Name

`ContractController`

## Methods

* [Coins-Contract-Address](../../doc/controllers/contract.md#coins-contract-address)
* [Contract-Address-Market-Chart](../../doc/controllers/contract.md#contract-address-market-chart)
* [Contract-Address-Market-Chart-Range](../../doc/controllers/contract.md#contract-address-market-chart-range)


# Coins-Contract-Address

This endpoint allows you to **query all the metadata (image, websites, socials, description, contract address, etc.) and market data (price, ATH, exchange tickers, etc.) of a coin from the CoinGecko coin page based on an asset platform and a particular token contract address**

```python
def coins_contract_address(self,
                          id,
                          contract_address)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Template, Required | asset platform ID <br> *refers to [`/asset_platforms`](/reference/asset-platforms-list). |
| `contract_address` | `str` | Template, Required | the contract address of token |

## Response Type

[`CoinsDataBase`](../../doc/models/coins-data-base.md)

## Example Usage

```python
id = 'ethereum'

contract_address = '0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48'

result = contract_controller.coins_contract_address(
    id,
    contract_address
)
print(result)
```


# Contract-Address-Market-Chart

This endpoint allows you to **get the historical chart data including time in UNIX, price, market cap and 24hr volume based on asset platform and particular token contract address**

```python
def contract_address_market_chart(self,
                                 id,
                                 contract_address,
                                 vs_currency,
                                 days,
                                 interval=None,
                                 precision=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Template, Required | asset platform ID <br> *refers to [`/asset_platforms`](/reference/asset-platforms-list). |
| `contract_address` | `str` | Template, Required | the contract address of token |
| `vs_currency` | `str` | Query, Required | target currency of market data <br> *refers to [`/simple/supported_vs_currencies`](/reference/simple-supported-currencies). |
| `days` | `str` | Query, Required | data up to number of days ago <br> You may use any integer for number of days |
| `interval` | [`IntervalEnum`](../../doc/models/interval-enum.md) | Query, Optional | data interval, leave empty for auto granularity Possible value: daily |
| `precision` | [`PrecisionEnum`](../../doc/models/precision-enum.md) | Query, Optional | decimal place for currency price value |

## Response Type

[`CoinsMarketChart`](../../doc/models/coins-market-chart.md)

## Example Usage

```python
id = 'ethereum'

contract_address = '0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48'

vs_currency = 'usd'

days = '1'

result = contract_controller.contract_address_market_chart(
    id,
    contract_address,
    vs_currency,
    days
)
print(result)
```


# Contract-Address-Market-Chart-Range

This endpoint allows you to **get the historical chart data within certain time range in UNIX along with price, market cap and 24hr volume based on asset platform and particular token contract address**

```python
def contract_address_market_chart_range(self,
                                       id,
                                       contract_address,
                                       vs_currency,
                                       mfrom,
                                       to,
                                       precision=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Template, Required | asset platform ID <br> *refers to [`/asset_platforms`](/reference/asset-platforms-list) |
| `contract_address` | `str` | Template, Required | the contract address of token |
| `vs_currency` | `str` | Query, Required | target currency of market data <br> *refers to [`/simple/supported_vs_currencies`](/reference/simple-supported-currencies). |
| `mfrom` | `int` | Query, Required | starting date in UNIX timestamp |
| `to` | `int` | Query, Required | ending date in UNIX timestamp |
| `precision` | [`PrecisionEnum`](../../doc/models/precision-enum.md) | Query, Optional | decimal place for currency price value |

## Response Type

[`CoinsMarketChartRange`](../../doc/models/coins-market-chart-range.md)

## Example Usage

```python
id = 'ethereum'

contract_address = '0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48'

vs_currency = 'usd'

mfrom = 1711929600

to = 1712275200

result = contract_controller.contract_address_market_chart_range(
    id,
    contract_address,
    vs_currency,
    mfrom,
    to
)
print(result)
```

