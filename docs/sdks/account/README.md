# Account

## Overview

Account and authentication endpoints

### Available Operations

* [create_api_key](#create_api_key) - Create API key
* [delete_api_key](#delete_api_key) - Delete API key
* [get_api_keys](#get_api_keys) - Get API keys
* [derive_api_key](#derive_api_key) - Derive API key
* [get_balance_allowance](#get_balance_allowance) - Get balance and allowance
* [update_balance_allowance](#update_balance_allowance) - Update balance and allowance
* [get_update_balance_allowance](#get_update_balance_allowance) - Update balance and allowance
* [get_closed_only_mode](#get_closed_only_mode) - Get closed-only mode status
* [get_builder_api_keys](#get_builder_api_keys) - Get builder API keys
* [create_builder_api_key](#create_builder_api_key) - Create builder API key
* [revoke_builder_api_key](#revoke_builder_api_key) - Revoke builder API key

## create_api_key

Creates a new API key for the authenticated Ethereum address.
The API key is deterministically generated from the address and nonce.


### Example Usage

<!-- UsageSnippet language="python" operationID="createApiKey" method="post" path="/auth/api-key" -->
```python
import os
from polymarket_clob import PolymarketClob, models


with PolymarketClob() as pc_client:

    res = pc_client.account.create_api_key(security=models.CreateAPIKeySecurity(
        poly_address=os.getenv("POLYMARKETCLOB_POLY_ADDRESS", ""),
        poly_signature=os.getenv("POLYMARKETCLOB_POLY_SIGNATURE", ""),
        poly_timestamp=os.getenv("POLYMARKETCLOB_POLY_TIMESTAMP", ""),
        poly_nonce=os.getenv("POLYMARKETCLOB_POLY_NONCE", ""),
    ))

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `security`                                                          | [models.CreateAPIKeySecurity](../../createapikeysecurity.md)        | :heavy_check_mark:                                                  | The security requirements to use for the request.                   |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.APIKeyResponse](../../models/apikeyresponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400, 401                          | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## delete_api_key

Deletes the API key used for authentication.
The API key to delete is determined from the authentication headers.


### Example Usage

<!-- UsageSnippet language="python" operationID="deleteApiKey" method="delete" path="/auth/api-key" -->
```python
import os
from polymarket_clob import PolymarketClob, models


with PolymarketClob(
    security=models.Security(
        poly_api_key=os.getenv("POLYMARKETCLOB_POLY_API_KEY", ""),
        poly_address=os.getenv("POLYMARKETCLOB_POLY_ADDRESS", ""),
        poly_signature=os.getenv("POLYMARKETCLOB_POLY_SIGNATURE", ""),
        poly_passphrase=os.getenv("POLYMARKETCLOB_POLY_PASSPHRASE", ""),
        poly_timestamp=os.getenv("POLYMARKETCLOB_POLY_TIMESTAMP", ""),
    ),
) as pc_client:

    res = pc_client.account.delete_api_key()

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[str](../../models/.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 401                               | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_api_keys

Retrieves all API keys for the authenticated user.


### Example Usage

<!-- UsageSnippet language="python" operationID="getApiKeys" method="get" path="/auth/api-keys" -->
```python
import os
from polymarket_clob import PolymarketClob, models


with PolymarketClob() as pc_client:

    res = pc_client.account.get_api_keys(security=models.GetAPIKeysSecurity(
        poly_address=os.getenv("POLYMARKETCLOB_POLY_ADDRESS", ""),
        poly_signature=os.getenv("POLYMARKETCLOB_POLY_SIGNATURE", ""),
        poly_timestamp=os.getenv("POLYMARKETCLOB_POLY_TIMESTAMP", ""),
        poly_nonce=os.getenv("POLYMARKETCLOB_POLY_NONCE", ""),
    ))

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `security`                                                          | [models.GetAPIKeysSecurity](../../getapikeyssecurity.md)            | :heavy_check_mark:                                                  | The security requirements to use for the request.                   |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.APIKeysResponse](../../models/apikeysresponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 401                               | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## derive_api_key

Derives an existing API key from an Ethereum address and nonce.
The API key must have been previously created using the same address and nonce.


### Example Usage

<!-- UsageSnippet language="python" operationID="deriveApiKey" method="get" path="/auth/derive-api-key" -->
```python
import os
from polymarket_clob import PolymarketClob, models


with PolymarketClob() as pc_client:

    res = pc_client.account.derive_api_key(security=models.DeriveAPIKeySecurity(
        poly_address=os.getenv("POLYMARKETCLOB_POLY_ADDRESS", ""),
        poly_signature=os.getenv("POLYMARKETCLOB_POLY_SIGNATURE", ""),
        poly_timestamp=os.getenv("POLYMARKETCLOB_POLY_TIMESTAMP", ""),
        poly_nonce=os.getenv("POLYMARKETCLOB_POLY_NONCE", ""),
    ))

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `security`                                                          | [models.DeriveAPIKeySecurity](../../deriveapikeysecurity.md)        | :heavy_check_mark:                                                  | The security requirements to use for the request.                   |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.APIKeyResponse](../../models/apikeyresponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400, 401                          | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_balance_allowance

Retrieves the balance and allowances for the authenticated user's address.
The address is determined from the API key authentication and signature type.


### Example Usage

<!-- UsageSnippet language="python" operationID="getBalanceAllowance" method="get" path="/balance-allowance" -->
```python
import os
from polymarket_clob import PolymarketClob, models


with PolymarketClob(
    security=models.Security(
        poly_api_key=os.getenv("POLYMARKETCLOB_POLY_API_KEY", ""),
        poly_address=os.getenv("POLYMARKETCLOB_POLY_ADDRESS", ""),
        poly_signature=os.getenv("POLYMARKETCLOB_POLY_SIGNATURE", ""),
        poly_passphrase=os.getenv("POLYMARKETCLOB_POLY_PASSPHRASE", ""),
        poly_timestamp=os.getenv("POLYMARKETCLOB_POLY_TIMESTAMP", ""),
    ),
) as pc_client:

    res = pc_client.account.get_balance_allowance(asset_type="COLLATERAL", token_id="0xabc123def456...", signature_type=0)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                             | Type                                                                                                  | Required                                                                                              | Description                                                                                           | Example                                                                                               |
| ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `asset_type`                                                                                          | [models.GetBalanceAllowanceAssetType](../../models/getbalanceallowanceassettype.md)                   | :heavy_check_mark:                                                                                    | Type of asset                                                                                         | COLLATERAL                                                                                            |
| `token_id`                                                                                            | *Optional[str]*                                                                                       | :heavy_minus_sign:                                                                                    | Token ID (asset ID). Defaults to "-1" for ERC20 collateral.                                           | 0xabc123def456...                                                                                     |
| `signature_type`                                                                                      | [Optional[models.GetBalanceAllowanceSignatureType]](../../models/getbalanceallowancesignaturetype.md) | :heavy_minus_sign:                                                                                    | Signature type for address derivation (0=EOA, 1=POLY_PROXY, 2=POLY_GNOSIS_SAFE)                       |                                                                                                       |
| `retries`                                                                                             | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                      | :heavy_minus_sign:                                                                                    | Configuration to override the default retry behavior of the client.                                   |                                                                                                       |

### Response

**[models.BalanceAllowanceResponse](../../models/balanceallowanceresponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400, 401                          | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## update_balance_allowance

Forces an update of the balance and allowances by fetching fresh data from the blockchain.
The address is determined from the API key authentication and signature type.


### Example Usage

<!-- UsageSnippet language="python" operationID="updateBalanceAllowance" method="put" path="/balance-allowance" -->
```python
import os
from polymarket_clob import PolymarketClob, models


with PolymarketClob(
    security=models.Security(
        poly_api_key=os.getenv("POLYMARKETCLOB_POLY_API_KEY", ""),
        poly_address=os.getenv("POLYMARKETCLOB_POLY_ADDRESS", ""),
        poly_signature=os.getenv("POLYMARKETCLOB_POLY_SIGNATURE", ""),
        poly_passphrase=os.getenv("POLYMARKETCLOB_POLY_PASSPHRASE", ""),
        poly_timestamp=os.getenv("POLYMARKETCLOB_POLY_TIMESTAMP", ""),
    ),
) as pc_client:

    res = pc_client.account.update_balance_allowance(asset_type="COLLATERAL", token_id="0xabc123def456...", signature_type=0)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                   | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 | Example                                                                                                     |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `asset_type`                                                                                                | [models.UpdateBalanceAllowanceAssetType](../../models/updatebalanceallowanceassettype.md)                   | :heavy_check_mark:                                                                                          | Type of asset                                                                                               | COLLATERAL                                                                                                  |
| `token_id`                                                                                                  | *Optional[str]*                                                                                             | :heavy_minus_sign:                                                                                          | Token ID (asset ID). Defaults to "-1" for ERC20 collateral.                                                 | 0xabc123def456...                                                                                           |
| `signature_type`                                                                                            | [Optional[models.UpdateBalanceAllowanceSignatureType]](../../models/updatebalanceallowancesignaturetype.md) | :heavy_minus_sign:                                                                                          | Signature type for address derivation (0=EOA, 1=POLY_PROXY, 2=POLY_GNOSIS_SAFE)                             |                                                                                                             |
| `retries`                                                                                                   | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                            | :heavy_minus_sign:                                                                                          | Configuration to override the default retry behavior of the client.                                         |                                                                                                             |

### Response

**[models.UpdateBalanceAllowanceResponse](../../models/updatebalanceallowanceresponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400, 401                          | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_update_balance_allowance

Forces an update of the balance and allowances by fetching fresh data from the blockchain.
The address is determined from the API key authentication and signature type.


### Example Usage

<!-- UsageSnippet language="python" operationID="getUpdateBalanceAllowance" method="get" path="/balance-allowance/update" -->
```python
import os
from polymarket_clob import PolymarketClob, models


with PolymarketClob(
    security=models.Security(
        poly_api_key=os.getenv("POLYMARKETCLOB_POLY_API_KEY", ""),
        poly_address=os.getenv("POLYMARKETCLOB_POLY_ADDRESS", ""),
        poly_signature=os.getenv("POLYMARKETCLOB_POLY_SIGNATURE", ""),
        poly_passphrase=os.getenv("POLYMARKETCLOB_POLY_PASSPHRASE", ""),
        poly_timestamp=os.getenv("POLYMARKETCLOB_POLY_TIMESTAMP", ""),
    ),
) as pc_client:

    res = pc_client.account.get_update_balance_allowance(asset_type="COLLATERAL", token_id="0xabc123def456...", signature_type=0)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                         | Type                                                                                                              | Required                                                                                                          | Description                                                                                                       | Example                                                                                                           |
| ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `asset_type`                                                                                                      | [models.GetUpdateBalanceAllowanceAssetType](../../models/getupdatebalanceallowanceassettype.md)                   | :heavy_check_mark:                                                                                                | Type of asset                                                                                                     | COLLATERAL                                                                                                        |
| `token_id`                                                                                                        | *Optional[str]*                                                                                                   | :heavy_minus_sign:                                                                                                | Token ID (asset ID). Defaults to "-1" for ERC20 collateral.                                                       | 0xabc123def456...                                                                                                 |
| `signature_type`                                                                                                  | [Optional[models.GetUpdateBalanceAllowanceSignatureType]](../../models/getupdatebalanceallowancesignaturetype.md) | :heavy_minus_sign:                                                                                                | Signature type for address derivation (0=EOA, 1=POLY_PROXY, 2=POLY_GNOSIS_SAFE)                                   |                                                                                                                   |
| `retries`                                                                                                         | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                  | :heavy_minus_sign:                                                                                                | Configuration to override the default retry behavior of the client.                                               |                                                                                                                   |

### Response

**[models.BalanceAllowanceResponse](../../models/balanceallowanceresponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400, 401                          | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_closed_only_mode

Retrieves the closed-only trading mode status for the authenticated user.

When closed-only mode is enabled, the user can only close existing positions
and cannot open new ones.


### Example Usage

<!-- UsageSnippet language="python" operationID="getClosedOnlyMode" method="get" path="/auth/ban-status/closed-only" -->
```python
import os
from polymarket_clob import PolymarketClob, models


with PolymarketClob(
    security=models.Security(
        poly_api_key=os.getenv("POLYMARKETCLOB_POLY_API_KEY", ""),
        poly_address=os.getenv("POLYMARKETCLOB_POLY_ADDRESS", ""),
        poly_signature=os.getenv("POLYMARKETCLOB_POLY_SIGNATURE", ""),
        poly_passphrase=os.getenv("POLYMARKETCLOB_POLY_PASSPHRASE", ""),
        poly_timestamp=os.getenv("POLYMARKETCLOB_POLY_TIMESTAMP", ""),
    ),
) as pc_client:

    res = pc_client.account.get_closed_only_mode()

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.ClosedOnlyResponse](../../models/closedonlyresponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 401, 404                          | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_builder_api_keys

Retrieves all active builder API keys owned by the authenticated user.

Requires Polymarket L2 Authentication.


### Example Usage

<!-- UsageSnippet language="python" operationID="getBuilderApiKeys" method="get" path="/auth/builder-api-key" -->
```python
import os
from polymarket_clob import PolymarketClob, models


with PolymarketClob(
    security=models.Security(
        poly_api_key=os.getenv("POLYMARKETCLOB_POLY_API_KEY", ""),
        poly_address=os.getenv("POLYMARKETCLOB_POLY_ADDRESS", ""),
        poly_signature=os.getenv("POLYMARKETCLOB_POLY_SIGNATURE", ""),
        poly_passphrase=os.getenv("POLYMARKETCLOB_POLY_PASSPHRASE", ""),
        poly_timestamp=os.getenv("POLYMARKETCLOB_POLY_TIMESTAMP", ""),
    ),
) as pc_client:

    res = pc_client.account.get_builder_api_keys()

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[List[str]](../../models/.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 401                               | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## create_builder_api_key

Creates a new builder API key for the authenticated user.

Requires Polymarket L2 Authentication. The owner is determined from the
L2 authentication headers.


### Example Usage

<!-- UsageSnippet language="python" operationID="createBuilderApiKey" method="post" path="/auth/builder-api-key" -->
```python
import os
from polymarket_clob import PolymarketClob, models


with PolymarketClob(
    security=models.Security(
        poly_api_key=os.getenv("POLYMARKETCLOB_POLY_API_KEY", ""),
        poly_address=os.getenv("POLYMARKETCLOB_POLY_ADDRESS", ""),
        poly_signature=os.getenv("POLYMARKETCLOB_POLY_SIGNATURE", ""),
        poly_passphrase=os.getenv("POLYMARKETCLOB_POLY_PASSPHRASE", ""),
        poly_timestamp=os.getenv("POLYMARKETCLOB_POLY_TIMESTAMP", ""),
    ),
) as pc_client:

    res = pc_client.account.create_builder_api_key()

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.BuilderAPIKeyResponse](../../models/builderapikeyresponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 401                               | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## revoke_builder_api_key

Revokes a builder API key.

Builder codes are tied to the authenticated user's profile. Authenticate with
standard CLOB L2 headers to revoke a builder API key associated with your account.


### Example Usage

<!-- UsageSnippet language="python" operationID="revokeBuilderApiKey" method="delete" path="/auth/builder-api-key" -->
```python
import os
from polymarket_clob import PolymarketClob, models


with PolymarketClob(
    security=models.Security(
        poly_api_key=os.getenv("POLYMARKETCLOB_POLY_API_KEY", ""),
        poly_address=os.getenv("POLYMARKETCLOB_POLY_ADDRESS", ""),
        poly_signature=os.getenv("POLYMARKETCLOB_POLY_SIGNATURE", ""),
        poly_passphrase=os.getenv("POLYMARKETCLOB_POLY_PASSPHRASE", ""),
        poly_timestamp=os.getenv("POLYMARKETCLOB_POLY_TIMESTAMP", ""),
    ),
) as pc_client:

    res = pc_client.account.revoke_builder_api_key()

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[str](../../models/.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400, 401                          | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |