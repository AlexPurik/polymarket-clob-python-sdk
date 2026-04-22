# MarketData

## Overview

### Available Operations

* [get_midpoints_get](#get_midpoints_get) - Get midpoint prices (query parameters)
* [get_midpoints_post](#get_midpoints_post) - Get midpoint prices (request body)
* [get_spread](#get_spread) - Get spread
* [get_spreads](#get_spreads) - Get spreads
* [get_last_trade_price](#get_last_trade_price) - Get last trade price
* [get_last_trades_prices_get](#get_last_trades_prices_get) - Get last trade prices (query parameters)
* [get_last_trades_prices_post](#get_last_trades_prices_post) - Get last trade prices (request body)
* [get_fee_rate](#get_fee_rate) - Get fee rate
* [get_fee_rate_by_path](#get_fee_rate_by_path) - Get fee rate by path parameter
* [get_tick_size](#get_tick_size) - Get tick size
* [get_tick_size_by_path](#get_tick_size_by_path) - Get tick size by path parameter
* [get_neg_risk](#get_neg_risk) - Get negative risk flag
* [get_neg_risk_by_path](#get_neg_risk_by_path) - Get negative risk flag by path parameter
* [get_price](#get_price) - Get market price
* [get_prices_get](#get_prices_get) - Get market prices (query parameters)
* [get_prices_post](#get_prices_post) - Get market prices (request body)
* [get_book](#get_book) - Get order book
* [get_books_get](#get_books_get) - Get order books (query parameters)
* [get_books_post](#get_books_post) - Get order books (request body)

## get_midpoints_get

Retrieves midpoint prices for multiple token IDs using query parameters.
The midpoint is calculated as the average of the best bid and best ask prices.


### Example Usage

<!-- UsageSnippet language="python" operationID="getMidpointsGet" method="get" path="/midpoints" -->
```python
from polymarket_clob import PolymarketClob


with PolymarketClob() as pc_client:

    res = pc_client.market_data.get_midpoints_get(token_ids="0xabc123...,0xdef456...")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         | Example                                                             |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `token_ids`                                                         | *str*                                                               | :heavy_check_mark:                                                  | Comma-separated list of token IDs                                   | 0xabc123...,0xdef456...                                             |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |                                                                     |

### Response

**[Dict[str, str]](../../models/.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400                               | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_midpoints_post

Retrieves midpoint prices for multiple token IDs using a request body.
The midpoint is calculated as the average of the best bid and best ask prices.


### Example Usage

<!-- UsageSnippet language="python" operationID="getMidpointsPost" method="post" path="/midpoints" -->
```python
from polymarket_clob import PolymarketClob


with PolymarketClob() as pc_client:

    res = pc_client.market_data.get_midpoints_post(request=[
        {
            "token_id": "0xabc123def456...",
        },
        {
            "token_id": "0xdef456abc123...",
        },
    ])

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `request`                                                           | [List[models.BookRequest]](../../models/.md)                        | :heavy_check_mark:                                                  | The request object to use for the request.                          |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[Dict[str, str]](../../models/.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400                               | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_spread

Retrieves the spread for a specific token ID.
The spread is the difference between the best ask and best bid prices.


### Example Usage

<!-- UsageSnippet language="python" operationID="getSpread" method="get" path="/spread" -->
```python
from polymarket_clob import PolymarketClob


with PolymarketClob() as pc_client:

    res = pc_client.market_data.get_spread(token_id="0xabc123def456...")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         | Example                                                             |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `token_id`                                                          | *str*                                                               | :heavy_check_mark:                                                  | Token ID (asset ID)                                                 | 0xabc123def456...                                                   |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |                                                                     |

### Response

**[models.GetSpreadResponse](../../models/getspreadresponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400, 404                          | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_spreads

Retrieves spreads for multiple token IDs.
The spread is the difference between the best ask and best bid prices.


### Example Usage

<!-- UsageSnippet language="python" operationID="getSpreads" method="post" path="/spreads" -->
```python
from polymarket_clob import PolymarketClob


with PolymarketClob() as pc_client:

    res = pc_client.market_data.get_spreads(request=[
        {
            "token_id": "0xabc123def456...",
        },
        {
            "token_id": "0xdef456abc123...",
        },
    ])

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `request`                                                           | [List[models.BookRequest]](../../models/.md)                        | :heavy_check_mark:                                                  | The request object to use for the request.                          |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[Dict[str, str]](../../models/.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400                               | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_last_trade_price

Retrieves the last trade price and side for a specific token ID.
Returns default values of "0.5" for price and empty string for side if no trades found.


### Example Usage

<!-- UsageSnippet language="python" operationID="getLastTradePrice" method="get" path="/last-trade-price" -->
```python
from polymarket_clob import PolymarketClob


with PolymarketClob() as pc_client:

    res = pc_client.market_data.get_last_trade_price(token_id="0xabc123def456...")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         | Example                                                             |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `token_id`                                                          | *str*                                                               | :heavy_check_mark:                                                  | Token ID (asset ID)                                                 | 0xabc123def456...                                                   |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |                                                                     |

### Response

**[models.GetLastTradePriceResponse](../../models/getlasttradepriceresponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400                               | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_last_trades_prices_get

Retrieves last trade prices for multiple token IDs using query parameters.
Maximum 500 token IDs can be requested per call.


### Example Usage

<!-- UsageSnippet language="python" operationID="getLastTradesPricesGet" method="get" path="/last-trades-prices" -->
```python
from polymarket_clob import PolymarketClob


with PolymarketClob() as pc_client:

    res = pc_client.market_data.get_last_trades_prices_get(token_ids="0xabc123...,0xdef456...")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         | Example                                                             |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `token_ids`                                                         | *str*                                                               | :heavy_check_mark:                                                  | Comma-separated list of token IDs (max 500)                         | 0xabc123...,0xdef456...                                             |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |                                                                     |

### Response

**[List[models.GetLastTradesPricesGetResponse]](../../models/.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400                               | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_last_trades_prices_post

Retrieves last trade prices for multiple token IDs using a request body.
Maximum 500 token IDs can be requested per call.


### Example Usage: exceeds_limit

<!-- UsageSnippet language="python" operationID="getLastTradesPricesPost" method="post" path="/last-trades-prices" example="exceeds_limit" -->
```python
from polymarket_clob import PolymarketClob


with PolymarketClob() as pc_client:

    res = pc_client.market_data.get_last_trades_prices_post(request=[])

    # Handle response
    print(res)

```
### Example Usage: invalid_payload

<!-- UsageSnippet language="python" operationID="getLastTradesPricesPost" method="post" path="/last-trades-prices" example="invalid_payload" -->
```python
from polymarket_clob import PolymarketClob


with PolymarketClob() as pc_client:

    res = pc_client.market_data.get_last_trades_prices_post(request=[
        {
            "token_id": "0xabc123def456...",
            "side": "BUY",
        },
    ])

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `request`                                                           | [List[models.BookRequest]](../../models/.md)                        | :heavy_check_mark:                                                  | The request object to use for the request.                          |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[List[models.GetLastTradesPricesPostResponse]](../../models/.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400                               | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_fee_rate

Retrieves the base fee rate for a specific token ID.
The fee rate can be provided either as a query parameter or as a path parameter.


### Example Usage

<!-- UsageSnippet language="python" operationID="getFeeRate" method="get" path="/fee-rate" -->
```python
from polymarket_clob import PolymarketClob


with PolymarketClob() as pc_client:

    res = pc_client.market_data.get_fee_rate(token_id="0xabc123def456...")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         | Example                                                             |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `token_id`                                                          | *Optional[str]*                                                     | :heavy_minus_sign:                                                  | Token ID (asset ID)                                                 | 0xabc123def456...                                                   |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |                                                                     |

### Response

**[models.FeeRate](../../models/feerate.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400, 404                          | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_fee_rate_by_path

Retrieves the base fee rate for a specific token ID using the token ID as a path parameter.


### Example Usage

<!-- UsageSnippet language="python" operationID="getFeeRateByPath" method="get" path="/fee-rate/{token_id}" -->
```python
from polymarket_clob import PolymarketClob


with PolymarketClob() as pc_client:

    res = pc_client.market_data.get_fee_rate_by_path(token_id="0xabc123def456...")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         | Example                                                             |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `token_id`                                                          | *str*                                                               | :heavy_check_mark:                                                  | Token ID (asset ID)                                                 | 0xabc123def456...                                                   |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |                                                                     |

### Response

**[models.FeeRate](../../models/feerate.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400, 404                          | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_tick_size

Retrieves the minimum tick size (price increment) for a specific token ID.
The tick size can be provided either as a query parameter or as a path parameter.


### Example Usage

<!-- UsageSnippet language="python" operationID="getTickSize" method="get" path="/tick-size" -->
```python
from polymarket_clob import PolymarketClob


with PolymarketClob() as pc_client:

    res = pc_client.market_data.get_tick_size(token_id="0xabc123def456...")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         | Example                                                             |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `token_id`                                                          | *Optional[str]*                                                     | :heavy_minus_sign:                                                  | Token ID (asset ID)                                                 | 0xabc123def456...                                                   |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |                                                                     |

### Response

**[models.TickSize](../../models/ticksize.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400, 404                          | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_tick_size_by_path

Retrieves the minimum tick size (price increment) for a specific token ID using the token ID as a path parameter.


### Example Usage

<!-- UsageSnippet language="python" operationID="getTickSizeByPath" method="get" path="/tick-size/{token_id}" -->
```python
from polymarket_clob import PolymarketClob


with PolymarketClob() as pc_client:

    res = pc_client.market_data.get_tick_size_by_path(token_id="0xabc123def456...")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         | Example                                                             |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `token_id`                                                          | *str*                                                               | :heavy_check_mark:                                                  | Token ID (asset ID)                                                 | 0xabc123def456...                                                   |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |                                                                     |

### Response

**[models.TickSize](../../models/ticksize.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400, 404                          | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_neg_risk

Retrieves the negative risk flag for a specific token ID.
The token ID can be provided either as a query parameter or as a path parameter.


### Example Usage

<!-- UsageSnippet language="python" operationID="getNegRisk" method="get" path="/neg-risk" -->
```python
from polymarket_clob import PolymarketClob


with PolymarketClob() as pc_client:

    res = pc_client.market_data.get_neg_risk(token_id="0xabc123def456...")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         | Example                                                             |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `token_id`                                                          | *Optional[str]*                                                     | :heavy_minus_sign:                                                  | Token ID (asset ID)                                                 | 0xabc123def456...                                                   |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |                                                                     |

### Response

**[models.NegRisk](../../models/negrisk.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400, 404                          | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_neg_risk_by_path

Retrieves the negative risk flag for a specific token ID using the token ID as a path parameter.


### Example Usage

<!-- UsageSnippet language="python" operationID="getNegRiskByPath" method="get" path="/neg-risk/{token_id}" -->
```python
from polymarket_clob import PolymarketClob


with PolymarketClob() as pc_client:

    res = pc_client.market_data.get_neg_risk_by_path(token_id="0xabc123def456...")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         | Example                                                             |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `token_id`                                                          | *str*                                                               | :heavy_check_mark:                                                  | Token ID (asset ID)                                                 | 0xabc123def456...                                                   |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |                                                                     |

### Response

**[models.NegRisk](../../models/negrisk.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400, 404                          | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_price

Retrieves the best market price for a specific token ID and side (bid or ask).
Returns the best bid price for BUY side or best ask price for SELL side.


### Example Usage

<!-- UsageSnippet language="python" operationID="getPrice" method="get" path="/price" -->
```python
from polymarket_clob import PolymarketClob


with PolymarketClob() as pc_client:

    res = pc_client.market_data.get_price(token_id="0xabc123def456...", side="BUY")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         | Example                                                             |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `token_id`                                                          | *str*                                                               | :heavy_check_mark:                                                  | Token ID (asset ID)                                                 | 0xabc123def456...                                                   |
| `side`                                                              | [models.GetPriceSide](../../models/getpriceside.md)                 | :heavy_check_mark:                                                  | Order side                                                          | BUY                                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |                                                                     |

### Response

**[models.GetPriceResponse](../../models/getpriceresponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400, 404                          | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_prices_get

Retrieves market prices for multiple token IDs and sides using query parameters.


### Example Usage

<!-- UsageSnippet language="python" operationID="getPricesGet" method="get" path="/prices" -->
```python
from polymarket_clob import PolymarketClob


with PolymarketClob() as pc_client:

    res = pc_client.market_data.get_prices_get(token_ids="0xabc123...,0xdef456...", sides="BUY,SELL")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                              | Type                                                                   | Required                                                               | Description                                                            | Example                                                                |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `token_ids`                                                            | *str*                                                                  | :heavy_check_mark:                                                     | Comma-separated list of token IDs                                      | 0xabc123...,0xdef456...                                                |
| `sides`                                                                | *str*                                                                  | :heavy_check_mark:                                                     | Comma-separated list of sides (BUY or SELL) corresponding to token IDs | BUY,SELL                                                               |
| `retries`                                                              | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)       | :heavy_minus_sign:                                                     | Configuration to override the default retry behavior of the client.    |                                                                        |

### Response

**[Dict[str, Dict[str, float]]](../../models/.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400, 404                          | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_prices_post

Retrieves market prices for multiple token IDs and sides using a request body.
Each request must include both token_id and side.


### Example Usage: invalid_payload

<!-- UsageSnippet language="python" operationID="getPricesPost" method="post" path="/prices" example="invalid_payload" -->
```python
from polymarket_clob import PolymarketClob


with PolymarketClob() as pc_client:

    res = pc_client.market_data.get_prices_post(request=[
        {
            "token_id": "0xabc123def456...",
            "side": "BUY",
        },
    ])

    # Handle response
    print(res)

```
### Example Usage: invalid_side

<!-- UsageSnippet language="python" operationID="getPricesPost" method="post" path="/prices" example="invalid_side" -->
```python
from polymarket_clob import PolymarketClob


with PolymarketClob() as pc_client:

    res = pc_client.market_data.get_prices_post(request=[
        {
            "token_id": "0xabc123def456...",
            "side": "BUY",
        },
    ])

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `request`                                                           | [List[models.BookRequest]](../../models/.md)                        | :heavy_check_mark:                                                  | The request object to use for the request.                          |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[Dict[str, Dict[str, float]]](../../models/.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400, 404                          | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_book

Retrieves the order book summary for a specific token ID.
Includes bids, asks, market details, and last trade price.


### Example Usage

<!-- UsageSnippet language="python" operationID="getBook" method="get" path="/book" -->
```python
from polymarket_clob import PolymarketClob


with PolymarketClob() as pc_client:

    res = pc_client.market_data.get_book(token_id="0xabc123def456...")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         | Example                                                             |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `token_id`                                                          | *str*                                                               | :heavy_check_mark:                                                  | Token ID (asset ID)                                                 | 0xabc123def456...                                                   |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |                                                                     |

### Response

**[models.OrderBookSummary](../../models/orderbooksummary.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400, 404                          | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_books_get

Retrieves order book summaries for multiple token IDs using query parameters.


### Example Usage

<!-- UsageSnippet language="python" operationID="getBooksGet" method="get" path="/books" -->
```python
from polymarket_clob import PolymarketClob


with PolymarketClob() as pc_client:

    res = pc_client.market_data.get_books_get(token_ids="0xabc123...,0xdef456...")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         | Example                                                             |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `token_ids`                                                         | *str*                                                               | :heavy_check_mark:                                                  | Comma-separated list of token IDs                                   | 0xabc123...,0xdef456...                                             |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |                                                                     |

### Response

**[List[models.OrderBookSummary]](../../models/.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_books_post

Retrieves order book summaries for multiple token IDs using a request body.


### Example Usage

<!-- UsageSnippet language="python" operationID="getBooksPost" method="post" path="/books" -->
```python
from polymarket_clob import PolymarketClob


with PolymarketClob() as pc_client:

    res = pc_client.market_data.get_books_post(request=[
        {
            "token_id": "0xabc123def456...",
        },
        {
            "token_id": "0xdef456abc123...",
        },
    ])

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `request`                                                           | [List[models.BookRequest]](../../models/.md)                        | :heavy_check_mark:                                                  | The request object to use for the request.                          |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[List[models.OrderBookSummary]](../../models/.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |