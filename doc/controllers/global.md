# Global

```python
mglobal_controller = client.mglobal
```

## Class Name

`GlobalController`

## Methods

* [Crypto-Global](../../doc/controllers/global.md#crypto-global)
* [Global-De Fi](../../doc/controllers/global.md#global-de-fi)


# Crypto-Global

This endpoint allows you **query cryptocurrency global data including active cryptocurrencies, markets, total crypto market cap and etc**

```python
def crypto_global(self)
```

## Response Type

[`Global`](../../doc/models/global.md)

## Example Usage

```python
result = mglobal_controller.crypto_global()
print(result)
```


# Global-De Fi

This endpoint allows you **query top 100 cryptocurrency global decentralized finance (DeFi) data including DeFi market cap, trading volume**

```python
def global_de_fi(self)
```

## Response Type

[`GlobalDeFi`](../../doc/models/global-de-fi.md)

## Example Usage

```python
result = mglobal_controller.global_de_fi()
print(result)
```

