# Coins

```python
coins_controller = client.coins
```

## Class Name

`CoinsController`

## Methods

* [Coins-List](../../doc/controllers/coins.md#coins-list)
* [Coins-Markets](../../doc/controllers/coins.md#coins-markets)
* [Coins-Id](../../doc/controllers/coins.md#coins-id)
* [Coins-Id-Tickers](../../doc/controllers/coins.md#coins-id-tickers)
* [Coins-Id-History](../../doc/controllers/coins.md#coins-id-history)
* [Coins-Id-Market-Chart](../../doc/controllers/coins.md#coins-id-market-chart)
* [Coins-Id-Market-Chart-Range](../../doc/controllers/coins.md#coins-id-market-chart-range)
* [Coins-Id-Ohlc](../../doc/controllers/coins.md#coins-id-ohlc)


# Coins-List

This endpoint allows you to **query all the supported coins on CoinGecko with coins ID, name and symbol**

```python
def coins_list(self,
              include_platform=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `include_platform` | `bool` | Query, Optional | include platform and token's contract addresses, default: false |

## Response Type

[`List[CoinsList]`](../../doc/models/coins-list.md)

## Example Usage

```python
result = coins_controller.coins_list()
print(result)
```

## Example Response *(as JSON)*

```json
[
  {
    "id": "0chain",
    "symbol": "zcn",
    "name": "Zus",
    "platforms": {
      "ethereum": "0xb9ef770b6a5e12e45983c5d80545258aa38f3b78",
      "polygon-pos": "0x8bb30e0e67b11b978a5040144c410e1ccddcba30"
    }
  },
  {
    "id": "01coin",
    "symbol": "zoc",
    "name": "01coin",
    "platforms": {}
  }
]
```


# Coins-Markets

This endpoint allows you to **query all the supported coins with price, market cap, volume and market related data**

```python
def coins_markets(self,
                 vs_currency,
                 ids=None,
                 names=None,
                 symbols=None,
                 include_tokens=None,
                 category=None,
                 order=None,
                 per_page=None,
                 page=None,
                 sparkline=None,
                 price_change_percentage=None,
                 locale=None,
                 precision=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `vs_currency` | `str` | Query, Required | target currency of coins and market data <br> *refers to [`/simple/supported_vs_currencies`](/reference/simple-supported-currencies). |
| `ids` | `str` | Query, Optional | coins' IDs, comma-separated if querying more than 1 coin. <br> *refers to [`/coins/list`](/reference/coins-list). |
| `names` | `str` | Query, Optional | coins' names, comma-separated if querying more than 1 coin. |
| `symbols` | `str` | Query, Optional | coins' symbols, comma-separated if querying more than 1 coin. |
| `include_tokens` | [`IncludeTokensEnum`](../../doc/models/include-tokens-enum.md) | Query, Optional | for `symbols` lookups, specify `all` to include all matching tokens <br> Default `top` returns top-ranked tokens (by market cap or volume) |
| `category` | `str` | Query, Optional | filter based on coins' category <br> *refers to [`/coins/categories/list`](/reference/coins-categories-list). |
| `order` | [`OrderEnum`](../../doc/models/order-enum.md) | Query, Optional | sort result by field, default: market_cap_desc |
| `per_page` | `int` | Query, Optional | total results per page, default: 100 <br> Valid values: 1...250 |
| `page` | `int` | Query, Optional | page through results, default: 1 |
| `sparkline` | `bool` | Query, Optional | include sparkline 7 days data, default: false |
| `price_change_percentage` | `str` | Query, Optional | include price change percentage timeframe, comma-separated if query more than 1 price change percentage timeframe <br> Valid values: 1h, 24h, 7d, 14d, 30d, 200d, 1y |
| `locale` | [`LocaleEnum`](../../doc/models/locale-enum.md) | Query, Optional | language background, default: en |
| `precision` | [`PrecisionEnum`](../../doc/models/precision-enum.md) | Query, Optional | decimal place for currency price value |

## Response Type

[`CoinsMarkets`](../../doc/models/coins-markets.md)

## Example Usage

```python
vs_currency = 'usd'

ids = 'bitcoin'

names = 'Bitcoin'

symbols = 'btc'

category = 'layer-1'

price_change_percentage = '1h'

result = coins_controller.coins_markets(
    vs_currency,
    ids=ids,
    names=names,
    symbols=symbols,
    category=category,
    price_change_percentage=price_change_percentage
)
print(result)
```


# Coins-Id

This endpoint allows you to **query all the metadata (image, websites, socials, description, contract address, etc.) and market data (price, ATH, exchange tickers, etc.) of a coin from the CoinGecko coin page based on a particular coin ID**

```python
def coins_id(self,
            id,
            localization=None,
            tickers=None,
            market_data=None,
            community_data=None,
            developer_data=None,
            sparkline=None,
            dex_pair_format=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Template, Required | coin ID <br> *refers to [`/coins/list`](/reference/coins-list). |
| `localization` | `bool` | Query, Optional | include all the localized languages in the response, default: true |
| `tickers` | `bool` | Query, Optional | include tickers data, default: true |
| `market_data` | `bool` | Query, Optional | include market data, default: true |
| `community_data` | `bool` | Query, Optional | include community data, default: true |
| `developer_data` | `bool` | Query, Optional | include developer data, default: true |
| `sparkline` | `bool` | Query, Optional | include sparkline 7 days data, default: false |
| `dex_pair_format` | [`DexPairFormatEnum`](../../doc/models/dex-pair-format-enum.md) | Query, Optional | set to `symbol` to display DEX pair base and target as symbols, default: `contract_address` |

## Response Type

[`CoinsDataBase`](../../doc/models/coins-data-base.md)

## Example Usage

```python
id = 'bitcoin'

result = coins_controller.coins_id(id)
print(result)
```


# Coins-Id-Tickers

This endpoint allows you to **query the coin tickers on both centralized exchange (CEX) and decentralized exchange (DEX) based on a particular coin ID**

```python
def coins_id_tickers(self,
                    id,
                    exchange_ids=None,
                    include_exchange_logo=None,
                    page=None,
                    order=None,
                    depth=None,
                    dex_pair_format=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Template, Required | coin ID <br> *refers to [`/coins/list`](/reference/coins-list). |
| `exchange_ids` | `str` | Query, Optional | exchange ID <br> *refers to [`/exchanges/list`](/reference/exchanges-list). |
| `include_exchange_logo` | `bool` | Query, Optional | include exchange logo, default: false |
| `page` | `int` | Query, Optional | page through results |
| `order` | [`Order1Enum`](../../doc/models/order-1-enum.md) | Query, Optional | use this to sort the order of responses, default: trust_score_desc |
| `depth` | `bool` | Query, Optional | include 2% orderbook depth, ie. `cost_to_move_up_usd` and `cost_to_move_down_usd` <br> Default: false |
| `dex_pair_format` | [`DexPairFormatEnum`](../../doc/models/dex-pair-format-enum.md) | Query, Optional | set to `symbol` to display DEX pair base and target as symbols, default: `contract_address` |

## Response Type

[`CoinsTickers`](../../doc/models/coins-tickers.md)

## Example Usage

```python
id = 'bitcoin'

exchange_ids = 'binance'

result = coins_controller.coins_id_tickers(
    id,
    exchange_ids=exchange_ids
)
print(result)
```


# Coins-Id-History

This endpoint allows you to **query the historical data (price, market cap, 24hrs volume, ...) at a given date for a coin based on a particular coin ID**

```python
def coins_id_history(self,
                    id,
                    date,
                    localization=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Template, Required | coin ID <br> *refers to [`/coins/list`](/reference/coins-list). |
| `date` | `str` | Query, Required | the date of data snapshot <br> Format: `dd-mm-yyyy` |
| `localization` | `bool` | Query, Optional | include all the localized languages in response, default: true |

## Response Type

[`CoinsHistoricalData`](../../doc/models/coins-historical-data.md)

## Example Usage

```python
id = 'bitcoin'

date = '30-12-2023'

result = coins_controller.coins_id_history(
    id,
    date
)
print(result)
```


# Coins-Id-Market-Chart

This endpoint allows you to **get the historical chart data of a coin including time in UNIX, price, market cap and 24hr volume based on particular coin ID**

```python
def coins_id_market_chart(self,
                         id,
                         vs_currency,
                         days,
                         interval=None,
                         precision=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Template, Required | coin ID <br> *refers to [`/coins/list`](/reference/coins-list). |
| `vs_currency` | `str` | Query, Required | target currency of market data <br> *refers to [`/simple/supported_vs_currencies`](/reference/simple-supported-currencies). |
| `days` | `str` | Query, Required | data up to number of days ago <br> You may use any integer for number of days |
| `interval` | [`IntervalEnum`](../../doc/models/interval-enum.md) | Query, Optional | data interval, leave empty for auto granularity Possible value: daily |
| `precision` | [`PrecisionEnum`](../../doc/models/precision-enum.md) | Query, Optional | decimal place for currency price value |

## Response Type

[`CoinsMarketChart`](../../doc/models/coins-market-chart.md)

## Example Usage

```python
id = 'bitcoin'

vs_currency = 'usd'

days = '1'

result = coins_controller.coins_id_market_chart(
    id,
    vs_currency,
    days
)
print(result)
```


# Coins-Id-Market-Chart-Range

This endpoint allows you to **get the historical chart data of a coin within certain time range in UNIX along with price, market cap and 24hr volume based on particular coin ID**

```python
def coins_id_market_chart_range(self,
                               id,
                               vs_currency,
                               mfrom,
                               to,
                               precision=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Template, Required | coin ID <br> *refers to [`/coins/list`](/reference/coins-list). |
| `vs_currency` | `str` | Query, Required | target currency of market data <br> *refers to [`/simple/supported_vs_currencies`](/reference/simple-supported-currencies). |
| `mfrom` | `int` | Query, Required | starting date in UNIX timestamp |
| `to` | `int` | Query, Required | ending date in UNIX timestamp |
| `precision` | [`PrecisionEnum`](../../doc/models/precision-enum.md) | Query, Optional | decimal place for currency price value |

## Response Type

[`CoinsMarketChartRange`](../../doc/models/coins-market-chart-range.md)

## Example Usage

```python
id = 'bitcoin'

vs_currency = 'usd'

mfrom = 1711929600

to = 1712275200

result = coins_controller.coins_id_market_chart_range(
    id,
    vs_currency,
    mfrom,
    to
)
print(result)
```


# Coins-Id-Ohlc

This endpoint allows you to **get the OHLC chart (Open, High, Low, Close) of a coin based on particular coin ID**

```python
def coins_id_ohlc(self,
                 id,
                 vs_currency,
                 days,
                 precision=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Template, Required | coin ID <br> *refers to [`/coins/list`](/reference/coins-list). |
| `vs_currency` | `str` | Query, Required | target currency of price data <br> *refers to [`/simple/supported_vs_currencies`](/reference/simple-supported-currencies). |
| `days` | [`DaysEnum`](../../doc/models/days-enum.md) | Query, Required | data up to number of days ago |
| `precision` | [`PrecisionEnum`](../../doc/models/precision-enum.md) | Query, Optional | decimal place for currency price value |

## Response Type

`List[float]`

## Example Usage

```python
id = 'bitcoin'

vs_currency = 'usd'

days = DaysEnum.ENUM_1

result = coins_controller.coins_id_ohlc(
    id,
    vs_currency,
    days
)
print(result)
```

## Example Response

```
[
  [
    1709395200000,
    61942,
    62211,
    61721,
    61845
  ],
  [
    1709409600000,
    61828,
    62139,
    61726,
    62139
  ],
  [
    1709424000000,
    62171,
    62210,
    61821,
    62068
  ]
]
```

