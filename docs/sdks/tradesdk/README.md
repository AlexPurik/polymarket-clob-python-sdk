# Trade

## Overview

Trade endpoints

### Available Operations

* [post_order](#post_order) - Post a new order
* [cancel_order](#cancel_order) - Cancel single order
* [post_orders](#post_orders) - Post multiple orders
* [cancel_orders](#cancel_orders) - Cancel multiple orders
* [get_orders](#get_orders) - Get user orders
* [get_order](#get_order) - Get single order by ID
* [cancel_all_orders](#cancel_all_orders) - Cancel all orders
* [cancel_market_orders](#cancel_market_orders) - Cancel orders for a market
* [send_heartbeat](#send_heartbeat) - Send heartbeat
* [send_heartbeat_v1](#send_heartbeat_v1) - Send heartbeat (v1)
* [get_order_scoring](#get_order_scoring) - Get order scoring status
* [get_orders_scoring](#get_orders_scoring) - Get scoring status for multiple orders
* [post_orders_scoring](#post_orders_scoring) - Get scoring status for multiple orders (POST)
* [get_trades](#get_trades) - Get trades
* [get_builder_trades](#get_builder_trades) - Get builder trades

## post_order

Creates a new order in the order book


### Example Usage: banned_address

<!-- UsageSnippet language="python" operationID="postOrder" method="post" path="/order" example="banned_address" -->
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

    res = pc_client.trade.post_order(order={
        "maker": "0x1234567890123456789012345678901234567890",
        "signer": "0x1234567890123456789012345678901234567890",
        "token_id": "0xabc123def456...",
        "maker_amount": "100000000",
        "taker_amount": "200000000",
        "side": "BUY",
        "expiration": "1735689600",
        "timestamp": "1735689600000",
        "metadata": "",
        "builder": "0x0000000000000000000000000000000000000000000000000000000000000000",
        "signature": "0x1234abcd...",
        "salt": 1234567890,
        "signature_type": 1,
    }, owner="f4f247b7-4ac7-ff29-a152-04fda0a8755a", order_type="GTC", defer_exec=False)

    # Handle response
    print(res)

```
### Example Usage: closed_only_mode

<!-- UsageSnippet language="python" operationID="postOrder" method="post" path="/order" example="closed_only_mode" -->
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

    res = pc_client.trade.post_order(order={
        "maker": "0x1234567890123456789012345678901234567890",
        "signer": "0x1234567890123456789012345678901234567890",
        "token_id": "0xabc123def456...",
        "maker_amount": "100000000",
        "taker_amount": "200000000",
        "side": "BUY",
        "expiration": "1735689600",
        "timestamp": "1735689600000",
        "metadata": "",
        "builder": "0x0000000000000000000000000000000000000000000000000000000000000000",
        "signature": "0x1234abcd...",
        "salt": 1234567890,
        "signature_type": 1,
    }, owner="f4f247b7-4ac7-ff29-a152-04fda0a8755a", order_type="GTC", defer_exec=False)

    # Handle response
    print(res)

```
### Example Usage: delayed_order

<!-- UsageSnippet language="python" operationID="postOrder" method="post" path="/order" example="delayed_order" -->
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

    res = pc_client.trade.post_order(order={
        "maker": "0x1234567890123456789012345678901234567890",
        "signer": "0x1234567890123456789012345678901234567890",
        "token_id": "0xabc123def456...",
        "maker_amount": "100000000",
        "taker_amount": "200000000",
        "side": "BUY",
        "expiration": "1735689600",
        "timestamp": "1735689600000",
        "metadata": "",
        "builder": "0x0000000000000000000000000000000000000000000000000000000000000000",
        "signature": "0x1234abcd...",
        "salt": 1234567890,
        "signature_type": 1,
    }, owner="f4f247b7-4ac7-ff29-a152-04fda0a8755a", order_type="GTC", defer_exec=False)

    # Handle response
    print(res)

```
### Example Usage: example

<!-- UsageSnippet language="python" operationID="postOrder" method="post" path="/order" example="example" -->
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

    res = pc_client.trade.post_order(order={
        "maker": "0x1234567890123456789012345678901234567890",
        "signer": "0x1234567890123456789012345678901234567890",
        "token_id": "0xabc123def456...",
        "maker_amount": "100000000",
        "taker_amount": "200000000",
        "side": "BUY",
        "expiration": "1735689600",
        "timestamp": "1735689600000",
        "metadata": "",
        "builder": "0x0000000000000000000000000000000000000000000000000000000000000000",
        "signature": "0x1234abcd...",
        "salt": 1234567890,
        "signature_type": 0,
    }, owner="f4f247b7-4ac7-ff29-a152-04fda0a8755a", order_type="GTC", defer_exec=False)

    # Handle response
    print(res)

```
### Example Usage: invalid_order

<!-- UsageSnippet language="python" operationID="postOrder" method="post" path="/order" example="invalid_order" -->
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

    res = pc_client.trade.post_order(order={
        "maker": "0x1234567890123456789012345678901234567890",
        "signer": "0x1234567890123456789012345678901234567890",
        "token_id": "0xabc123def456...",
        "maker_amount": "100000000",
        "taker_amount": "200000000",
        "side": "BUY",
        "expiration": "1735689600",
        "timestamp": "1735689600000",
        "metadata": "",
        "builder": "0x0000000000000000000000000000000000000000000000000000000000000000",
        "signature": "0x1234abcd...",
        "salt": 1234567890,
        "signature_type": 1,
    }, owner="f4f247b7-4ac7-ff29-a152-04fda0a8755a", order_type="GTC", defer_exec=False)

    # Handle response
    print(res)

```
### Example Usage: invalid_payload

<!-- UsageSnippet language="python" operationID="postOrder" method="post" path="/order" example="invalid_payload" -->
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

    res = pc_client.trade.post_order(order={
        "maker": "0x1234567890123456789012345678901234567890",
        "signer": "0x1234567890123456789012345678901234567890",
        "token_id": "0xabc123def456...",
        "maker_amount": "100000000",
        "taker_amount": "200000000",
        "side": "BUY",
        "expiration": "1735689600",
        "timestamp": "1735689600000",
        "metadata": "",
        "builder": "0x0000000000000000000000000000000000000000000000000000000000000000",
        "signature": "0x1234abcd...",
        "salt": 1234567890,
        "signature_type": 1,
    }, owner="f4f247b7-4ac7-ff29-a152-04fda0a8755a", order_type="GTC", defer_exec=False)

    # Handle response
    print(res)

```
### Example Usage: live_order

<!-- UsageSnippet language="python" operationID="postOrder" method="post" path="/order" example="live_order" -->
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

    res = pc_client.trade.post_order(order={
        "maker": "0x1234567890123456789012345678901234567890",
        "signer": "0x1234567890123456789012345678901234567890",
        "token_id": "0xabc123def456...",
        "maker_amount": "100000000",
        "taker_amount": "200000000",
        "side": "BUY",
        "expiration": "1735689600",
        "timestamp": "1735689600000",
        "metadata": "",
        "builder": "0x0000000000000000000000000000000000000000000000000000000000000000",
        "signature": "0x1234abcd...",
        "salt": 1234567890,
        "signature_type": 1,
    }, owner="f4f247b7-4ac7-ff29-a152-04fda0a8755a", order_type="GTC", defer_exec=False)

    # Handle response
    print(res)

```
### Example Usage: matched_order

<!-- UsageSnippet language="python" operationID="postOrder" method="post" path="/order" example="matched_order" -->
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

    res = pc_client.trade.post_order(order={
        "maker": "0x1234567890123456789012345678901234567890",
        "signer": "0x1234567890123456789012345678901234567890",
        "token_id": "0xabc123def456...",
        "maker_amount": "100000000",
        "taker_amount": "200000000",
        "side": "BUY",
        "expiration": "1735689600",
        "timestamp": "1735689600000",
        "metadata": "",
        "builder": "0x0000000000000000000000000000000000000000000000000000000000000000",
        "signature": "0x1234abcd...",
        "salt": 1234567890,
        "signature_type": 1,
    }, owner="f4f247b7-4ac7-ff29-a152-04fda0a8755a", order_type="GTC", defer_exec=False)

    # Handle response
    print(res)

```
### Example Usage: owner_mismatch

<!-- UsageSnippet language="python" operationID="postOrder" method="post" path="/order" example="owner_mismatch" -->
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

    res = pc_client.trade.post_order(order={
        "maker": "0x1234567890123456789012345678901234567890",
        "signer": "0x1234567890123456789012345678901234567890",
        "token_id": "0xabc123def456...",
        "maker_amount": "100000000",
        "taker_amount": "200000000",
        "side": "BUY",
        "expiration": "1735689600",
        "timestamp": "1735689600000",
        "metadata": "",
        "builder": "0x0000000000000000000000000000000000000000000000000000000000000000",
        "signature": "0x1234abcd...",
        "salt": 1234567890,
        "signature_type": 1,
    }, owner="f4f247b7-4ac7-ff29-a152-04fda0a8755a", order_type="GTC", defer_exec=False)

    # Handle response
    print(res)

```
### Example Usage: signer_mismatch

<!-- UsageSnippet language="python" operationID="postOrder" method="post" path="/order" example="signer_mismatch" -->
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

    res = pc_client.trade.post_order(order={
        "maker": "0x1234567890123456789012345678901234567890",
        "signer": "0x1234567890123456789012345678901234567890",
        "token_id": "0xabc123def456...",
        "maker_amount": "100000000",
        "taker_amount": "200000000",
        "side": "BUY",
        "expiration": "1735689600",
        "timestamp": "1735689600000",
        "metadata": "",
        "builder": "0x0000000000000000000000000000000000000000000000000000000000000000",
        "signature": "0x1234abcd...",
        "salt": 1234567890,
        "signature_type": 1,
    }, owner="f4f247b7-4ac7-ff29-a152-04fda0a8755a", order_type="GTC", defer_exec=False)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                 | Type                                                                      | Required                                                                  | Description                                                               | Example                                                                   |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `order`                                                                   | [models.Order](../../models/order.md)                                     | :heavy_check_mark:                                                        | N/A                                                                       |                                                                           |
| `owner`                                                                   | *str*                                                                     | :heavy_check_mark:                                                        | UUID of the API key owner                                                 | f4f247b7-4ac7-ff29-a152-04fda0a8755a                                      |
| `order_type`                                                              | [Optional[models.SendOrderOrderType]](../../models/sendorderordertype.md) | :heavy_minus_sign:                                                        | Time in force                                                             |                                                                           |
| `defer_exec`                                                              | *Optional[bool]*                                                          | :heavy_minus_sign:                                                        | Whether to defer execution                                                |                                                                           |
| `retries`                                                                 | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)          | :heavy_minus_sign:                                                        | Configuration to override the default retry behavior of the client.       |                                                                           |

### Response

**[models.SendOrderResponse](../../models/sendorderresponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400, 401                          | application/json                  |
| errors.ErrorResponse              | 500, 503                          | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## cancel_order

Cancels a single order by its ID. Works even in cancel-only mode.


### Example Usage: canceled

<!-- UsageSnippet language="python" operationID="cancelOrder" method="delete" path="/order" example="canceled" -->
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

    res = pc_client.trade.cancel_order(order_id="0xabcdef1234567890abcdef1234567890abcdef12")

    # Handle response
    print(res)

```
### Example Usage: invalid_order_id

<!-- UsageSnippet language="python" operationID="cancelOrder" method="delete" path="/order" example="invalid_order_id" -->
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

    res = pc_client.trade.cancel_order(order_id="0xabcdef1234567890abcdef1234567890abcdef12")

    # Handle response
    print(res)

```
### Example Usage: invalid_payload

<!-- UsageSnippet language="python" operationID="cancelOrder" method="delete" path="/order" example="invalid_payload" -->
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

    res = pc_client.trade.cancel_order(order_id="0xabcdef1234567890abcdef1234567890abcdef12")

    # Handle response
    print(res)

```
### Example Usage: not_canceled

<!-- UsageSnippet language="python" operationID="cancelOrder" method="delete" path="/order" example="not_canceled" -->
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

    res = pc_client.trade.cancel_order(order_id="0xabcdef1234567890abcdef1234567890abcdef12")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         | Example                                                             |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `order_id`                                                          | *str*                                                               | :heavy_check_mark:                                                  | Order ID (order hash) to cancel                                     | 0xabcdef1234567890abcdef1234567890abcdef12                          |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |                                                                     |

### Response

**[models.CancelOrdersResponse](../../models/cancelordersresponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400, 401                          | application/json                  |
| errors.ErrorResponse              | 500, 503                          | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## post_orders

Creates multiple new orders in the order book. Orders are processed in parallel.
Maximum 15 orders per request.


### Example Usage: banned_address

<!-- UsageSnippet language="python" operationID="postOrders" method="post" path="/orders" example="banned_address" -->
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

    res = pc_client.trade.post_orders(request=[])

    # Handle response
    print(res)

```
### Example Usage: closed_only_mode

<!-- UsageSnippet language="python" operationID="postOrders" method="post" path="/orders" example="closed_only_mode" -->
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

    res = pc_client.trade.post_orders(request=[])

    # Handle response
    print(res)

```
### Example Usage: empty_payload

<!-- UsageSnippet language="python" operationID="postOrders" method="post" path="/orders" example="empty_payload" -->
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

    res = pc_client.trade.post_orders(request=[])

    # Handle response
    print(res)

```
### Example Usage: example

<!-- UsageSnippet language="python" operationID="postOrders" method="post" path="/orders" example="example" -->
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

    res = pc_client.trade.post_orders(request=[
        {
            "order": {
                "maker": "0x1234567890123456789012345678901234567890",
                "signer": "0x1234567890123456789012345678901234567890",
                "token_id": "0xabc123def456...",
                "maker_amount": "100000000",
                "taker_amount": "200000000",
                "side": "BUY",
                "expiration": "1735689600",
                "timestamp": "1735689600000",
                "metadata": "",
                "builder": "0x0000000000000000000000000000000000000000000000000000000000000000",
                "signature": "0x1234abcd...",
                "salt": 1234567890,
                "signature_type": 0,
            },
            "owner": "f4f247b7-4ac7-ff29-a152-04fda0a8755a",
        },
        {
            "order": {
                "maker": "0x1234567890123456789012345678901234567890",
                "signer": "0x1234567890123456789012345678901234567890",
                "token_id": "0xdef456abc789...",
                "maker_amount": "200000000",
                "taker_amount": "100000000",
                "side": "SELL",
                "expiration": "1735689600",
                "timestamp": "1735689600000",
                "metadata": "",
                "builder": "0x0000000000000000000000000000000000000000000000000000000000000000",
                "signature": "0x5678efgh...",
                "salt": 1234567891,
                "signature_type": 0,
            },
            "owner": "f4f247b7-4ac7-ff29-a152-04fda0a8755a",
        },
    ])

    # Handle response
    print(res)

```
### Example Usage: invalid_payload

<!-- UsageSnippet language="python" operationID="postOrders" method="post" path="/orders" example="invalid_payload" -->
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

    res = pc_client.trade.post_orders(request=[
        {
            "order": {
                "maker": "0x1234567890123456789012345678901234567890",
                "signer": "0x1234567890123456789012345678901234567890",
                "token_id": "0xabc123def456...",
                "maker_amount": "100000000",
                "taker_amount": "200000000",
                "side": "BUY",
                "expiration": "1735689600",
                "timestamp": "1735689600000",
                "metadata": "",
                "builder": "0x0000000000000000000000000000000000000000000000000000000000000000",
                "signature": "0x1234abcd...",
                "salt": 1234567890,
                "signature_type": 2,
            },
            "owner": "f4f247b7-4ac7-ff29-a152-04fda0a8755a",
        },
    ])

    # Handle response
    print(res)

```
### Example Usage: mixed_results

<!-- UsageSnippet language="python" operationID="postOrders" method="post" path="/orders" example="mixed_results" -->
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

    res = pc_client.trade.post_orders(request=[])

    # Handle response
    print(res)

```
### Example Usage: owner_mismatch

<!-- UsageSnippet language="python" operationID="postOrders" method="post" path="/orders" example="owner_mismatch" -->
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

    res = pc_client.trade.post_orders(request=[
        {
            "order": {
                "maker": "0x1234567890123456789012345678901234567890",
                "signer": "0x1234567890123456789012345678901234567890",
                "token_id": "0xabc123def456...",
                "maker_amount": "100000000",
                "taker_amount": "200000000",
                "side": "BUY",
                "expiration": "1735689600",
                "timestamp": "1735689600000",
                "metadata": "",
                "builder": "0x0000000000000000000000000000000000000000000000000000000000000000",
                "signature": "0x1234abcd...",
                "salt": 1234567890,
                "signature_type": 2,
            },
            "owner": "f4f247b7-4ac7-ff29-a152-04fda0a8755a",
        },
    ])

    # Handle response
    print(res)

```
### Example Usage: signer_mismatch

<!-- UsageSnippet language="python" operationID="postOrders" method="post" path="/orders" example="signer_mismatch" -->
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

    res = pc_client.trade.post_orders(request=[
        {
            "order": {
                "maker": "0x1234567890123456789012345678901234567890",
                "signer": "0x1234567890123456789012345678901234567890",
                "token_id": "0xabc123def456...",
                "maker_amount": "100000000",
                "taker_amount": "200000000",
                "side": "BUY",
                "expiration": "1735689600",
                "timestamp": "1735689600000",
                "metadata": "",
                "builder": "0x0000000000000000000000000000000000000000000000000000000000000000",
                "signature": "0x1234abcd...",
                "salt": 1234567890,
                "signature_type": 2,
            },
            "owner": "f4f247b7-4ac7-ff29-a152-04fda0a8755a",
        },
    ])

    # Handle response
    print(res)

```
### Example Usage: too_many_orders

<!-- UsageSnippet language="python" operationID="postOrders" method="post" path="/orders" example="too_many_orders" -->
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

    res = pc_client.trade.post_orders(request=[
        {
            "order": {
                "maker": "0x1234567890123456789012345678901234567890",
                "signer": "0x1234567890123456789012345678901234567890",
                "token_id": "0xabc123def456...",
                "maker_amount": "100000000",
                "taker_amount": "200000000",
                "side": "BUY",
                "expiration": "1735689600",
                "timestamp": "1735689600000",
                "metadata": "",
                "builder": "0x0000000000000000000000000000000000000000000000000000000000000000",
                "signature": "0x1234abcd...",
                "salt": 1234567890,
                "signature_type": 2,
            },
            "owner": "f4f247b7-4ac7-ff29-a152-04fda0a8755a",
        },
    ])

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `request`                                                           | [List[models.SendOrder]](../../models/.md)                          | :heavy_check_mark:                                                  | The request object to use for the request.                          |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[List[models.SendOrderResponse]](../../models/.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400, 401                          | application/json                  |
| errors.ErrorResponse              | 500, 503                          | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## cancel_orders

Cancels multiple orders by their IDs. Maximum 3000 orders per request.
Duplicate order IDs in the request are automatically ignored.
Works even in cancel-only mode.


### Example Usage: all_canceled

<!-- UsageSnippet language="python" operationID="cancelOrders" method="delete" path="/orders" example="all_canceled" -->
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

    res = pc_client.trade.cancel_orders(request=[
        "<value 1>",
        "<value 2>",
        "<value 3>",
    ])

    # Handle response
    print(res)

```
### Example Usage: invalid_order_id

<!-- UsageSnippet language="python" operationID="cancelOrders" method="delete" path="/orders" example="invalid_order_id" -->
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

    res = pc_client.trade.cancel_orders(request=[
        "<value 1>",
        "<value 2>",
        "<value 3>",
    ])

    # Handle response
    print(res)

```
### Example Usage: invalid_payload

<!-- UsageSnippet language="python" operationID="cancelOrders" method="delete" path="/orders" example="invalid_payload" -->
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

    res = pc_client.trade.cancel_orders(request=[])

    # Handle response
    print(res)

```
### Example Usage: mixed

<!-- UsageSnippet language="python" operationID="cancelOrders" method="delete" path="/orders" example="mixed" -->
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

    res = pc_client.trade.cancel_orders(request=[
        "<value 1>",
        "<value 2>",
    ])

    # Handle response
    print(res)

```
### Example Usage: partial

<!-- UsageSnippet language="python" operationID="cancelOrders" method="delete" path="/orders" example="partial" -->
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

    res = pc_client.trade.cancel_orders(request=[])

    # Handle response
    print(res)

```
### Example Usage: too_many_orders

<!-- UsageSnippet language="python" operationID="cancelOrders" method="delete" path="/orders" example="too_many_orders" -->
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

    res = pc_client.trade.cancel_orders(request=[
        "<value 1>",
        "<value 2>",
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

**[models.CancelOrdersResponse](../../models/cancelordersresponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400, 401                          | application/json                  |
| errors.ErrorResponse              | 500, 503                          | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_orders

Retrieves open orders for the authenticated user. Returns paginated results.
Builder-authenticated clients can also use this endpoint to retrieve orders attributed to their builder account.


### Example Usage

<!-- UsageSnippet language="python" operationID="getOrders" method="get" path="/data/orders" example="example" -->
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

    res = pc_client.trade.get_orders(id="0xabcdef1234567890abcdef1234567890abcdef12", market="0x0000000000000000000000000000000000000000000000000000000000000001", asset_id="0xabc123def456...", next_cursor="MA==")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         | Example                                                             |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *Optional[str]*                                                     | :heavy_minus_sign:                                                  | Order ID (hash) to filter by specific order                         | 0xabcdef1234567890abcdef1234567890abcdef12                          |
| `market`                                                            | *Optional[str]*                                                     | :heavy_minus_sign:                                                  | Market (condition ID) to filter orders                              | 0x0000000000000000000000000000000000000000000000000000000000000001  |
| `asset_id`                                                          | *Optional[str]*                                                     | :heavy_minus_sign:                                                  | Asset ID (token ID) to filter orders                                | 0xabc123def456...                                                   |
| `next_cursor`                                                       | *Optional[str]*                                                     | :heavy_minus_sign:                                                  | Cursor for pagination (base64 encoded offset)                       | MA==                                                                |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |                                                                     |

### Response

**[models.OrdersResponse](../../models/ordersresponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400, 401                          | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_order

Retrieves a specific order by its ID (order hash) for the authenticated user.
Builder-authenticated clients can also use this endpoint to retrieve orders attributed to their builder account.


### Example Usage

<!-- UsageSnippet language="python" operationID="getOrder" method="get" path="/order/{orderID}" -->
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

    res = pc_client.trade.get_order(order_id="0x0000000000000000000000000000000000000000000000000000000000000001")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         | Example                                                             |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `order_id`                                                          | *str*                                                               | :heavy_check_mark:                                                  | Order ID (order hash)                                               | 0x0000000000000000000000000000000000000000000000000000000000000001  |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |                                                                     |

### Response

**[models.OpenOrder](../../models/openorder.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400, 401, 404                     | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## cancel_all_orders

Cancels all open orders for the authenticated user. Works even in cancel-only mode.


### Example Usage: canceled

<!-- UsageSnippet language="python" operationID="cancelAllOrders" method="delete" path="/cancel-all" example="canceled" -->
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

    res = pc_client.trade.cancel_all_orders()

    # Handle response
    print(res)

```
### Example Usage: mixed

<!-- UsageSnippet language="python" operationID="cancelAllOrders" method="delete" path="/cancel-all" example="mixed" -->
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

    res = pc_client.trade.cancel_all_orders()

    # Handle response
    print(res)

```
### Example Usage: no_orders

<!-- UsageSnippet language="python" operationID="cancelAllOrders" method="delete" path="/cancel-all" example="no_orders" -->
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

    res = pc_client.trade.cancel_all_orders()

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.CancelOrdersResponse](../../models/cancelordersresponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 401                               | application/json                  |
| errors.ErrorResponse              | 500, 503                          | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## cancel_market_orders

Cancels all open orders for the authenticated user in a specific market (condition) and asset.
Works even in cancel-only mode.


### Example Usage: canceled

<!-- UsageSnippet language="python" operationID="cancelMarketOrders" method="delete" path="/cancel-market-orders" example="canceled" -->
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

    res = pc_client.trade.cancel_market_orders(market="0x0000000000000000000000000000000000000000000000000000000000000001", asset_id="0xabc123def456...")

    # Handle response
    print(res)

```
### Example Usage: mixed

<!-- UsageSnippet language="python" operationID="cancelMarketOrders" method="delete" path="/cancel-market-orders" example="mixed" -->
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

    res = pc_client.trade.cancel_market_orders(market="0x0000000000000000000000000000000000000000000000000000000000000001", asset_id="0xabc123def456...")

    # Handle response
    print(res)

```
### Example Usage: no_orders

<!-- UsageSnippet language="python" operationID="cancelMarketOrders" method="delete" path="/cancel-market-orders" example="no_orders" -->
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

    res = pc_client.trade.cancel_market_orders(market="0x0000000000000000000000000000000000000000000000000000000000000001", asset_id="0xabc123def456...")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         | Example                                                             |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `market`                                                            | *str*                                                               | :heavy_check_mark:                                                  | Market (condition ID)                                               | 0x0000000000000000000000000000000000000000000000000000000000000001  |
| `asset_id`                                                          | *str*                                                               | :heavy_check_mark:                                                  | Asset ID (token ID)                                                 | 0xabc123def456...                                                   |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |                                                                     |

### Response

**[models.CancelOrdersResponse](../../models/cancelordersresponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400, 401                          | application/json                  |
| errors.ErrorResponse              | 500, 503                          | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## send_heartbeat

Sends a heartbeat signal to maintain active session status.
If heartbeats are not sent regularly, all open orders for the user will be automatically canceled.
This is useful for automated trading systems that need to ensure orders are canceled
if the system becomes unresponsive.


### Example Usage

<!-- UsageSnippet language="python" operationID="sendHeartbeat" method="post" path="/heartbeats" -->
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

    res = pc_client.trade.send_heartbeat()

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.HeartbeatResponse](../../models/heartbeatresponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 401                               | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## send_heartbeat_v1

Sends a heartbeat signal with session tracking via heartbeat ID.

The first request should include an empty or initial heartbeat_id. The response will contain
a new heartbeat_id that must be used in subsequent requests. If the provided heartbeat_id
doesn't match the expected value, the request will fail.

If heartbeats are not sent regularly, all open orders for the user will be automatically canceled.
This is useful for automated trading systems that need to ensure orders are canceled
if the system becomes unresponsive.


### Example Usage: first_heartbeat

<!-- UsageSnippet language="python" operationID="sendHeartbeatV1" method="post" path="/v1/heartbeats" example="first_heartbeat" -->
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

    res = pc_client.trade.send_heartbeat_v1(heartbeat_id="")

    # Handle response
    print(res)

```
### Example Usage: subsequent_heartbeat

<!-- UsageSnippet language="python" operationID="sendHeartbeatV1" method="post" path="/v1/heartbeats" example="subsequent_heartbeat" -->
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

    res = pc_client.trade.send_heartbeat_v1(heartbeat_id="550e8400-e29b-41d4-a716-446655440000")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                                                                                                   | Type                                                                                                                                                                                        | Required                                                                                                                                                                                    | Description                                                                                                                                                                                 | Example                                                                                                                                                                                     |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `heartbeat_id`                                                                                                                                                                              | *str*                                                                                                                                                                                       | :heavy_check_mark:                                                                                                                                                                          | The heartbeat ID from the previous response. For the first request,<br/>this should be empty or a new UUID. Subsequent requests must use<br/>the heartbeat_id returned from the previous response.<br/> | 550e8400-e29b-41d4-a716-446655440000                                                                                                                                                        |
| `retries`                                                                                                                                                                                   | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                                                                            | :heavy_minus_sign:                                                                                                                                                                          | Configuration to override the default retry behavior of the client.                                                                                                                         |                                                                                                                                                                                             |

### Response

**[models.HeartbeatV1Response](../../models/heartbeatv1response.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.HeartbeatErrorResponse     | 400                               | application/json                  |
| errors.ErrorResponse              | 401                               | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_order_scoring

Checks if a specific order is currently scoring for rewards.

An order is considered "scoring" if it meets all the criteria for earning maker rewards:
- The order is live on a rewards-eligible market
- The order meets the minimum size requirements
- The order is within the valid spread range
- The order has been live for the required duration


### Example Usage: not_scoring

<!-- UsageSnippet language="python" operationID="getOrderScoring" method="get" path="/order-scoring" example="not_scoring" -->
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

    res = pc_client.trade.get_order_scoring(order_id="0xabcdef1234567890abcdef1234567890abcdef1234567890abcdef1234567890")

    # Handle response
    print(res)

```
### Example Usage: scoring

<!-- UsageSnippet language="python" operationID="getOrderScoring" method="get" path="/order-scoring" example="scoring" -->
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

    res = pc_client.trade.get_order_scoring(order_id="0xabcdef1234567890abcdef1234567890abcdef1234567890abcdef1234567890")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         | Example                                                             |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `order_id`                                                          | *str*                                                               | :heavy_check_mark:                                                  | The order ID (order hash) to check scoring status for               | 0xabcdef1234567890abcdef1234567890abcdef1234567890abcdef1234567890  |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |                                                                     |

### Response

**[models.OrderScoringResponse](../../models/orderscoringresponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400, 401, 404                     | application/json                  |
| errors.ErrorResponse              | 500, 503                          | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_orders_scoring

Checks if multiple orders are currently scoring for rewards.

An order is considered "scoring" if it meets all the criteria for earning maker rewards:
- The order is live on a rewards-eligible market
- The order meets the minimum size requirements
- The order is within the valid spread range
- The order has been live for the required duration


### Example Usage

<!-- UsageSnippet language="python" operationID="getOrdersScoring" method="get" path="/orders-scoring" -->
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

    res = pc_client.trade.get_orders_scoring(order_ids=[
        "0xabcdef1234567890abcdef1234567890abcdef1234567890abcdef1234567890",
        "0x1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef",
    ])

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                                                      | Type                                                                                                                                           | Required                                                                                                                                       | Description                                                                                                                                    | Example                                                                                                                                        |
| ---------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `order_ids`                                                                                                                                    | List[*str*]                                                                                                                                    | :heavy_check_mark:                                                                                                                             | Array of order IDs (order hashes) to check scoring status for                                                                                  | [<br/>"0xabcdef1234567890abcdef1234567890abcdef1234567890abcdef1234567890",<br/>"0x1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef"<br/>] |
| `retries`                                                                                                                                      | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                               | :heavy_minus_sign:                                                                                                                             | Configuration to override the default retry behavior of the client.                                                                            |                                                                                                                                                |

### Response

**[Dict[str, bool]](../../models/.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400, 401                          | application/json                  |
| errors.ErrorResponse              | 500, 503                          | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## post_orders_scoring

Checks if multiple orders are currently scoring for rewards.
This POST variant accepts order IDs in the request body.

An order is considered "scoring" if it meets all the criteria for earning maker rewards:
- The order is live on a rewards-eligible market
- The order meets the minimum size requirements
- The order is within the valid spread range
- The order has been live for the required duration


### Example Usage: invalid_order_id

<!-- UsageSnippet language="python" operationID="postOrdersScoring" method="post" path="/orders-scoring" example="invalid_order_id" -->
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

    res = pc_client.trade.post_orders_scoring(request=[])

    # Handle response
    print(res)

```
### Example Usage: invalid_payload

<!-- UsageSnippet language="python" operationID="postOrdersScoring" method="post" path="/orders-scoring" example="invalid_payload" -->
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

    res = pc_client.trade.post_orders_scoring(request=[
        "<value 1>",
        "<value 2>",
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

**[Dict[str, bool]](../../models/.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400, 401                          | application/json                  |
| errors.ErrorResponse              | 500, 503                          | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_trades

Retrieves trades for the authenticated user. Returns paginated results.
Requires readonly or level 2 API key authentication.


### Example Usage

<!-- UsageSnippet language="python" operationID="getTrades" method="get" path="/trades" example="example" -->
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

    res = pc_client.trade.get_trades(maker_address="0x1234567890123456789012345678901234567890", id="trade-123", market="0x0000000000000000000000000000000000000000000000000000000000000001", asset_id="15871154585880608648532107628464183779895785213830018178010423617714102767076", before="1700000000", after="1600000000", next_cursor="MA==")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                     | Type                                                                          | Required                                                                      | Description                                                                   | Example                                                                       |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `maker_address`                                                               | *str*                                                                         | :heavy_check_mark:                                                            | Maker address to filter trades                                                | 0x1234567890123456789012345678901234567890                                    |
| `id`                                                                          | *Optional[str]*                                                               | :heavy_minus_sign:                                                            | Trade ID to filter by specific trade                                          | trade-123                                                                     |
| `market`                                                                      | *Optional[str]*                                                               | :heavy_minus_sign:                                                            | Market (condition ID) to filter trades                                        | 0x0000000000000000000000000000000000000000000000000000000000000001            |
| `asset_id`                                                                    | *Optional[str]*                                                               | :heavy_minus_sign:                                                            | Asset ID (token ID) to filter trades                                          | 15871154585880608648532107628464183779895785213830018178010423617714102767076 |
| `before`                                                                      | *Optional[str]*                                                               | :heavy_minus_sign:                                                            | Filter trades before this Unix timestamp                                      | 1700000000                                                                    |
| `after`                                                                       | *Optional[str]*                                                               | :heavy_minus_sign:                                                            | Filter trades after this Unix timestamp                                       | 1600000000                                                                    |
| `next_cursor`                                                                 | *Optional[str]*                                                               | :heavy_minus_sign:                                                            | Cursor for pagination (base64 encoded offset)                                 | MA==                                                                          |
| `retries`                                                                     | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)              | :heavy_minus_sign:                                                            | Configuration to override the default retry behavior of the client.           |                                                                               |

### Response

**[models.TradesResponse](../../models/tradesresponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400, 401                          | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_builder_trades

Retrieves originated trades for a given builder.
Builders can only see their own originated trades.


### Example Usage

<!-- UsageSnippet language="python" operationID="getBuilderTrades" method="get" path="/builder/trades" example="example" -->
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

    res = pc_client.trade.get_builder_trades(id="trade-123", builder="0199bfa0-f4c1-7a98-9c2b-b29cc6d39e10", market="0x0000000000000000000000000000000000000000000000000000000000000001", asset_id="15871154585880608648532107628464183779895785213830018178010423617714102767076", before="1700000000", after="1600000000", next_cursor="MA==")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                               | Type                                                                                                    | Required                                                                                                | Description                                                                                             | Example                                                                                                 |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                    | *Optional[str]*                                                                                         | :heavy_minus_sign:                                                                                      | Trade ID to filter by specific trade                                                                    | trade-123                                                                                               |
| `builder`                                                                                               | *Optional[str]*                                                                                         | :heavy_minus_sign:                                                                                      | Builder identifier (automatically set from authenticated builder, or can be specified with admin token) | 0199bfa0-f4c1-7a98-9c2b-b29cc6d39e10                                                                    |
| `market`                                                                                                | *Optional[str]*                                                                                         | :heavy_minus_sign:                                                                                      | Market (condition ID) to filter trades                                                                  | 0x0000000000000000000000000000000000000000000000000000000000000001                                      |
| `asset_id`                                                                                              | *Optional[str]*                                                                                         | :heavy_minus_sign:                                                                                      | Asset ID (token ID) to filter trades                                                                    | 15871154585880608648532107628464183779895785213830018178010423617714102767076                           |
| `before`                                                                                                | *Optional[str]*                                                                                         | :heavy_minus_sign:                                                                                      | Filter trades before this Unix timestamp                                                                | 1700000000                                                                                              |
| `after`                                                                                                 | *Optional[str]*                                                                                         | :heavy_minus_sign:                                                                                      | Filter trades after this Unix timestamp                                                                 | 1600000000                                                                                              |
| `next_cursor`                                                                                           | *Optional[str]*                                                                                         | :heavy_minus_sign:                                                                                      | Cursor for pagination (base64 encoded offset)                                                           | MA==                                                                                                    |
| `retries`                                                                                               | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                        | :heavy_minus_sign:                                                                                      | Configuration to override the default retry behavior of the client.                                     |                                                                                                         |

### Response

**[models.BuilderTradesResponse](../../models/buildertradesresponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400, 401                          | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |