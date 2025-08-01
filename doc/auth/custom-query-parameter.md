
# Custom Query Parameter



Documentation for accessing and setting credentials for apiKeyQueryParam.

## Auth Credentials

| Name | Type | Description | Getter |
|  --- | --- | --- | --- |
| x_cg_demo_api_key | `str` | - | `x_cg_demo_api_key` |



**Note:** Auth credentials can be set using `ApiKeyQueryParamCredentials` object, passed in as named parameter `api_key_query_param_credentials` in the client initialization.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```python
from coingeckopublicapiv3.coingeckopublicapiv_3_client import Coingeckopublicapiv3Client
from coingeckopublicapiv3.http.auth.api_key_query_param import ApiKeyQueryParamCredentials

client = Coingeckopublicapiv3Client(
    api_key_query_param_credentials=ApiKeyQueryParamCredentials(
        x_cg_demo_api_key='x_cg_demo_api_key'
    )
)
```


