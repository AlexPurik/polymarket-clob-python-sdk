# Data

## Overview

### Available Operations

* [get_time](#get_time) - Get server time
* [get_midpoint](#get_midpoint) - Get midpoint price

## get_time

Returns the current Unix timestamp of the server.
This can be used to synchronize client time with server time.


### Example Usage

<!-- UsageSnippet language="python" operationID="getTime" method="get" path="/time" -->
```python
from polymarket_clob import PolymarketClob


with PolymarketClob() as pc_client:

    res = pc_client.data.get_time()

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[int](../../models/.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_midpoint

Retrieves the midpoint price for a specific token ID.
The midpoint is calculated as the average of the best bid and best ask prices.


### Example Usage

<!-- UsageSnippet language="python" operationID="getMidpoint" method="get" path="/midpoint" -->
```python
from polymarket_clob import PolymarketClob


with PolymarketClob() as pc_client:

    res = pc_client.data.get_midpoint(token_id="0xabc123def456...")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         | Example                                                             |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `token_id`                                                          | *str*                                                               | :heavy_check_mark:                                                  | Token ID (asset ID)                                                 | 0xabc123def456...                                                   |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |                                                                     |

### Response

**[models.GetMidpointResponse](../../models/getmidpointresponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400, 404                          | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |