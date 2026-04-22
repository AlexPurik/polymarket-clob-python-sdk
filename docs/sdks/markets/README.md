# Markets

## Overview

Market data endpoints

### Available Operations

* [get_simplified_markets](#get_simplified_markets) - Get simplified markets
* [get_sampling_markets](#get_sampling_markets) - Get sampling markets
* [get_sampling_simplified_markets](#get_sampling_simplified_markets) - Get sampling simplified markets
* [get_clob_market_info](#get_clob_market_info) - Get CLOB market info
* [get_market_by_token](#get_market_by_token) - Get market by token
* [get_markets_live_activity](#get_markets_live_activity) - Get live activity markets by condition IDs
* [get_market_live_activity](#get_market_live_activity) - Get live activity market by condition ID
* [get_prices_history](#get_prices_history) - Get prices history
* [get_batch_prices_history](#get_batch_prices_history) - Get batch prices history

## get_simplified_markets

Get simplified markets

### Example Usage

<!-- UsageSnippet language="python" operationID="getSimplifiedMarkets" method="get" path="/simplified-markets" -->
```python
from polymarket_clob import PolymarketClob


with PolymarketClob() as pc_client:

    res = pc_client.markets.get_simplified_markets()

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `next_cursor`                                                       | *Optional[str]*                                                     | :heavy_minus_sign:                                                  | N/A                                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.PaginatedSimplifiedMarkets](../../models/paginatedsimplifiedmarkets.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_sampling_markets

Get sampling markets

### Example Usage

<!-- UsageSnippet language="python" operationID="getSamplingMarkets" method="get" path="/sampling-markets" -->
```python
from polymarket_clob import PolymarketClob


with PolymarketClob() as pc_client:

    res = pc_client.markets.get_sampling_markets()

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `next_cursor`                                                       | *Optional[str]*                                                     | :heavy_minus_sign:                                                  | N/A                                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.PaginatedMarkets](../../models/paginatedmarkets.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_sampling_simplified_markets

Get sampling simplified markets

### Example Usage

<!-- UsageSnippet language="python" operationID="getSamplingSimplifiedMarkets" method="get" path="/sampling-simplified-markets" -->
```python
from polymarket_clob import PolymarketClob


with PolymarketClob() as pc_client:

    res = pc_client.markets.get_sampling_simplified_markets()

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `next_cursor`                                                       | *Optional[str]*                                                     | :heavy_minus_sign:                                                  | N/A                                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.PaginatedSimplifiedMarkets](../../models/paginatedsimplifiedmarkets.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_clob_market_info

Returns all CLOB-level parameters for a market in a single call —
tokens, tick size, base fees, rewards, RFQ status, and fee details.


### Example Usage

<!-- UsageSnippet language="python" operationID="getClobMarketInfo" method="get" path="/clob-markets/{condition_id}" -->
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

    res = pc_client.markets.get_clob_market_info(condition_id="0xbd31dc8a20211944f6b70f31557f1001557b59905b7738480ca09bd4532f84af")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         | Example                                                             |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `condition_id`                                                      | *str*                                                               | :heavy_check_mark:                                                  | The condition ID of the market                                      | 0xbd31dc8a20211944f6b70f31557f1001557b59905b7738480ca09bd4532f84af  |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |                                                                     |

### Response

**[models.ClobMarketDetails](../../models/clobmarketdetails.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400                               | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_market_by_token

Returns the parent market for a given token ID. Useful when you have
a token ID and need to resolve its parent market without knowing the
condition ID in advance.


### Example Usage

<!-- UsageSnippet language="python" operationID="getMarketByToken" method="get" path="/markets-by-token/{token_id}" -->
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

    res = pc_client.markets.get_market_by_token(token_id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `token_id`                                                          | *str*                                                               | :heavy_check_mark:                                                  | The token ID to look up the parent market for                       |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.MarketByTokenResponse](../../models/marketbytokenresponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400, 404                          | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_markets_live_activity

Returns minimal market information for multiple markets, optimized for live activity widgets (e.g., iOS Live Activities, Android widgets)

### Example Usage

<!-- UsageSnippet language="python" operationID="getMarketsLiveActivity" method="post" path="/markets/live-activity" -->
```python
from polymarket_clob import PolymarketClob


with PolymarketClob() as pc_client:

    res = pc_client.markets.get_markets_live_activity(request=[
        "0x1234...",
        "0x5678...",
    ])

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `request`                                                           | [List[str]](../../models/.md)                                       | :heavy_check_mark:                                                  | The request object to use for the request.                          |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[List[models.LiveActivityMarket]](../../models/.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_market_live_activity

Returns minimal market information optimized for live activity widgets (e.g., iOS Live Activities, Android widgets)

### Example Usage

<!-- UsageSnippet language="python" operationID="getMarketLiveActivity" method="get" path="/markets/live-activity/{condition_id}" -->
```python
from polymarket_clob import PolymarketClob


with PolymarketClob() as pc_client:

    res = pc_client.markets.get_market_live_activity(condition_id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `condition_id`                                                      | *str*                                                               | :heavy_check_mark:                                                  | The condition ID of the market                                      |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.LiveActivityMarket](../../models/liveactivitymarket.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_prices_history

Retrieve historical price data for a market.

### Example Usage

<!-- UsageSnippet language="python" operationID="getPricesHistory" method="get" path="/prices-history" -->
```python
from polymarket_clob import PolymarketClob


with PolymarketClob() as pc_client:

    res = pc_client.markets.get_prices_history(market="<value>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                             | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `market`                                                                              | *str*                                                                                 | :heavy_check_mark:                                                                    | The market (asset id) to query.                                                       |
| `start_ts`                                                                            | *Optional[float]*                                                                     | :heavy_minus_sign:                                                                    | Filter by items after this unix timestamp.                                            |
| `end_ts`                                                                              | *Optional[float]*                                                                     | :heavy_minus_sign:                                                                    | Filter by items before this unix timestamp.                                           |
| `interval`                                                                            | [Optional[models.GetPricesHistoryInterval]](../../models/getpriceshistoryinterval.md) | :heavy_minus_sign:                                                                    | Time interval for data aggregation.                                                   |
| `fidelity`                                                                            | *Optional[int]*                                                                       | :heavy_minus_sign:                                                                    | Accuracy of the data expressed in minutes. Default is 1 minute.                       |
| `retries`                                                                             | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                      | :heavy_minus_sign:                                                                    | Configuration to override the default retry behavior of the client.                   |

### Response

**[models.PricesHistoryResponse](../../models/priceshistoryresponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400                               | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_batch_prices_history

Retrieve historical price data for multiple markets in a single request.

### Example Usage

<!-- UsageSnippet language="python" operationID="getBatchPricesHistory" method="post" path="/batch-prices-history" -->
```python
from polymarket_clob import PolymarketClob


with PolymarketClob() as pc_client:

    res = pc_client.markets.get_batch_prices_history(markets=[])

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `markets`                                                           | List[*str*]                                                         | :heavy_check_mark:                                                  | List of market asset ids to query. Maximum 20.                      |
| `start_ts`                                                          | *Optional[float]*                                                   | :heavy_minus_sign:                                                  | Filter by items after this unix timestamp (seconds).                |
| `end_ts`                                                            | *Optional[float]*                                                   | :heavy_minus_sign:                                                  | Filter by items before this unix timestamp (seconds).               |
| `interval`                                                          | [Optional[models.Interval]](../../models/interval.md)               | :heavy_minus_sign:                                                  | Time interval for data aggregation.                                 |
| `fidelity`                                                          | *Optional[int]*                                                     | :heavy_minus_sign:                                                  | Accuracy of the data expressed in minutes. Default is 1 minute.     |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.BatchPricesHistoryResponse](../../models/batchpriceshistoryresponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400                               | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |