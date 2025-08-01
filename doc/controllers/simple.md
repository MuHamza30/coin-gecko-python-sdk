# Simple

```python
simple_controller = client.simple
```

## Class Name

`SimpleController`

## Methods

* [Simple-Price](../../doc/controllers/simple.md#simple-price)
* [Simple-Token-Price](../../doc/controllers/simple.md#simple-token-price)
* [Simple-Supported-Currencies](../../doc/controllers/simple.md#simple-supported-currencies)


# Simple-Price

This endpoint allows you to **query the prices of one or more coins by using their unique Coin API IDs**

```python
def simple_price(self,
                vs_currencies,
                ids=None,
                names=None,
                symbols=None,
                include_tokens=None,
                include_market_cap=None,
                include_24_hr_vol=None,
                include_24_hr_change=None,
                include_last_updated_at=None,
                precision=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `vs_currencies` | `str` | Query, Required | target currency of coins, comma-separated if querying more than 1 currency. <br> *refers to [`/simple/supported_vs_currencies`](/reference/simple-supported-currencies). |
| `ids` | `str` | Query, Optional | coins' IDs, comma-separated if querying more than 1 coin. <br> *refers to [`/coins/list`](/reference/coins-list). |
| `names` | `str` | Query, Optional | coins' names, comma-separated if querying more than 1 coin. |
| `symbols` | `str` | Query, Optional | coins' symbols, comma-separated if querying more than 1 coin. |
| `include_tokens` | [`IncludeTokensEnum`](../../doc/models/include-tokens-enum.md) | Query, Optional | for `symbols` lookups, specify `all` to include all matching tokens <br> Default `top` returns top-ranked tokens (by market cap or volume) |
| `include_market_cap` | `bool` | Query, Optional | include market capitalization, default: false |
| `include_24_hr_vol` | `bool` | Query, Optional | include 24hr volume, default: false |
| `include_24_hr_change` | `bool` | Query, Optional | include 24hr change, default: false |
| `include_last_updated_at` | `bool` | Query, Optional | include last updated price time in UNIX, default: false |
| `precision` | [`PrecisionEnum`](../../doc/models/precision-enum.md) | Query, Optional | decimal place for currency price value |

## Response Type

[`SimplePrice`](../../doc/models/simple-price.md)

## Example Usage

```python
vs_currencies = 'usd'

ids = 'bitcoin'

names = 'Bitcoin'

symbols = 'btc'

result = simple_controller.simple_price(
    vs_currencies,
    ids=ids,
    names=names,
    symbols=symbols
)
print(result)
```


# Simple-Token-Price

This endpoint allows you to **query one or more token prices using their token contract addresses**

```python
def simple_token_price(self,
                      id,
                      contract_addresses,
                      vs_currencies,
                      include_market_cap=None,
                      include_24_hr_vol=None,
                      include_24_hr_change=None,
                      include_last_updated_at=None,
                      precision=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Template, Required | asset platform's ID <br> *refers to [`/asset_platforms`](/reference/asset-platforms-list). |
| `contract_addresses` | `str` | Query, Required | the contract address of a token |
| `vs_currencies` | `str` | Query, Required | target currency of coins, comma-separated if querying more than 1 currency. <br> *refers to [`/simple/supported_vs_currencies`](/reference/simple-supported-currencies). |
| `include_market_cap` | `bool` | Query, Optional | include market capitalization, default: false |
| `include_24_hr_vol` | `bool` | Query, Optional | include 24hr volume, default: false |
| `include_24_hr_change` | `bool` | Query, Optional | include 24hr change <br> default: false |
| `include_last_updated_at` | `bool` | Query, Optional | include last updated price time in UNIX , default: false |
| `precision` | [`PrecisionEnum`](../../doc/models/precision-enum.md) | Query, Optional | decimal place for currency price value |

## Response Type

[`SimpleTokenPrice`](../../doc/models/simple-token-price.md)

## Example Usage

```python
id = 'ethereum'

contract_addresses = '0x2260fac5e5542a773aa44fbcfedf7c193bc2c599'

vs_currencies = 'usd'

result = simple_controller.simple_token_price(
    id,
    contract_addresses,
    vs_currencies
)
print(result)
```


# Simple-Supported-Currencies

This endpoint allows you to **query all the supported currencies on CoinGecko**

```python
def simple_supported_currencies(self)
```

## Response Type

`List[str]`

## Example Usage

```python
result = simple_controller.simple_supported_currencies()
print(result)
```

## Example Response

```
[
  "btc",
  "eth",
  "ltc",
  "bch",
  "bnb",
  "eos",
  "xrp",
  "xlm",
  "link",
  "dot",
  "yfi",
  "usd",
  "aed",
  "ars",
  "aud",
  "bdt",
  "bhd",
  "bmd",
  "brl",
  "cad",
  "chf",
  "clp",
  "cny",
  "czk",
  "dkk",
  "eur",
  "gbp",
  "gel",
  "hkd",
  "huf",
  "idr",
  "ils",
  "inr",
  "jpy",
  "krw",
  "kwd",
  "lkr",
  "mmk",
  "mxn",
  "myr",
  "ngn",
  "nok",
  "nzd",
  "php",
  "pkr",
  "pln",
  "rub",
  "sar",
  "sek",
  "sgd",
  "thb",
  "try",
  "twd",
  "uah",
  "vef",
  "vnd",
  "zar",
  "xdr",
  "xag",
  "xau",
  "bits",
  "sats"
]
```

