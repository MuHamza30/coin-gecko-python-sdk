
# Custom Header Signature



Documentation for accessing and setting credentials for apiKeyAuth.

## Auth Credentials

| Name | Type | Description | Getter |
|  --- | --- | --- | --- |
| x-cg-demo-api-key | `str` | - | `x_cg_demo_api_key` |



**Note:** Auth credentials can be set using `ApiKeyAuthCredentials` object, passed in as named parameter `api_key_auth_credentials` in the client initialization.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```python
from coingeckopublicapiv3.coingeckopublicapiv_3_client import Coingeckopublicapiv3Client
from coingeckopublicapiv3.http.auth.api_key_auth import ApiKeyAuthCredentials

client = Coingeckopublicapiv3Client(
    api_key_auth_credentials=ApiKeyAuthCredentials(
        x_cg_demo_api_key='x-cg-demo-api-key'
    )
)
```


