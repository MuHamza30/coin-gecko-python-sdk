
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| http_client_instance | `HttpClient` | The Http Client passed from the sdk user for making requests |
| override_http_client_configuration | `bool` | The value which determines to override properties of the passed Http Client from the sdk user |
| http_call_back | `HttpCallBack` | The callback value that is invoked before and after an HTTP call is made to an endpoint |
| timeout | `float` | The value to use for connection timeout. <br> **Default: 60** |
| max_retries | `int` | The number of times to retry an endpoint call if it fails. <br> **Default: 0** |
| backoff_factor | `float` | A backoff factor to apply between attempts after the second try. <br> **Default: 2** |
| retry_statuses | `Array of int` | The http statuses on which retry is to be done. <br> **Default: [408, 413, 429, 500, 502, 503, 504, 521, 522, 524]** |
| retry_methods | `Array of string` | The http methods on which retry is to be done. <br> **Default: ['GET', 'PUT']** |
| api_key_auth_credentials | [`ApiKeyAuthCredentials`](auth/custom-header-signature.md) | The credential object for Custom Header Signature |
| api_key_query_param_credentials | [`ApiKeyQueryParamCredentials`](auth/custom-query-parameter.md) | The credential object for Custom Query Parameter |

The API client can be initialized as follows:

```python
from coingeckopublicapiv3.coingeckopublicapiv_3_client import Coingeckopublicapiv3Client
from coingeckopublicapiv3.configuration import Environment
from coingeckopublicapiv3.http.auth.api_key_auth import ApiKeyAuthCredentials
from coingeckopublicapiv3.http.auth.api_key_query_param import ApiKeyQueryParamCredentials

client = Coingeckopublicapiv3Client(
    api_key_auth_credentials=ApiKeyAuthCredentials(
        x_cg_demo_api_key='x-cg-demo-api-key'
    ),
    api_key_query_param_credentials=ApiKeyQueryParamCredentials(
        x_cg_demo_api_key='x_cg_demo_api_key'
    ),
    environment=Environment.PRODUCTION
)
```

## CoinGecko Public API V3 Client

The gateway for the SDK. This class acts as a factory for the Controllers and also holds the configuration of the SDK.

## Controllers

| Name | Description |
|  --- | --- |
| ping | Gets PingController |
| simple | Gets SimpleController |
| coins | Gets CoinsController |
| contract | Gets ContractController |
| asset_platforms | Gets AssetPlatformsController |
| categories | Gets CategoriesController |
| exchanges | Gets ExchangesController |
| derivatives | Gets DerivativesController |
| nf_ts_beta | Gets NFTsBetaController |
| exchange_rates | Gets ExchangeRatesController |
| search | Gets SearchController |
| trending | Gets TrendingController |
| mglobal | Gets GlobalController |
| companies_beta | Gets CompaniesBetaController |

