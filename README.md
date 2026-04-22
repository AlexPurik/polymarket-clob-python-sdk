# polymarket-clob

Developer-friendly & type-safe Python SDK specifically catered to leverage *polymarket-clob* API.

[![Built by Speakeasy](https://img.shields.io/badge/Built_by-SPEAKEASY-374151?style=for-the-badge&labelColor=f3f4f6)](https://www.speakeasy.com/?utm_source=polymarket-clob&utm_campaign=python)
[![License: MIT](https://img.shields.io/badge/LICENSE_//_MIT-3b5bdb?style=for-the-badge&labelColor=eff6ff)](https://opensource.org/licenses/MIT)


<br /><br />
> [!IMPORTANT]
> This SDK is not yet ready for production use. To complete setup please follow the steps outlined in your [workspace](https://app.speakeasy.com/org/purevenue/my-workspace). Delete this section before > publishing to a package manager.

<!-- Start Summary [summary] -->
## Summary

Polymarket CLOB API: Polymarket CLOB API Reference
<!-- End Summary [summary] -->

<!-- Start Table of Contents [toc] -->
## Table of Contents
<!-- $toc-max-depth=2 -->
* [polymarket-clob](#polymarket-clob)
  * [SDK Installation](#sdk-installation)
  * [IDE Support](#ide-support)
  * [SDK Example Usage](#sdk-example-usage)
  * [Authentication](#authentication)
  * [Available Resources and Operations](#available-resources-and-operations)
  * [Retries](#retries)
  * [Error Handling](#error-handling)
  * [Server Selection](#server-selection)
  * [Custom HTTP Client](#custom-http-client)
  * [Resource Management](#resource-management)
  * [Debugging](#debugging)
* [Development](#development)
  * [Maturity](#maturity)
  * [Contributions](#contributions)

<!-- End Table of Contents [toc] -->

<!-- Start SDK Installation [installation] -->
## SDK Installation

> [!TIP]
> To finish publishing your SDK to PyPI you must [run your first generation action](https://www.speakeasy.com/docs/github-setup#step-by-step-guide).


> [!NOTE]
> **Python version upgrade policy**
>
> Once a Python version reaches its [official end of life date](https://devguide.python.org/versions/), a 3-month grace period is provided for users to upgrade. Following this grace period, the minimum python version supported in the SDK will be updated.

The SDK can be installed with *uv*, *pip*, or *poetry* package managers.

### uv

*uv* is a fast Python package installer and resolver, designed as a drop-in replacement for pip and pip-tools. It's recommended for its speed and modern Python tooling capabilities.

```bash
uv add git+<UNSET>.git
```

### PIP

*PIP* is the default package installer for Python, enabling easy installation and management of packages from PyPI via the command line.

```bash
pip install git+<UNSET>.git
```

### Poetry

*Poetry* is a modern tool that simplifies dependency management and package publishing by using a single `pyproject.toml` file to handle project metadata and dependencies.

```bash
poetry add git+<UNSET>.git
```

### Shell and script usage with `uv`

You can use this SDK in a Python shell with [uv](https://docs.astral.sh/uv/) and the `uvx` command that comes with it like so:

```shell
uvx --from polymarket-clob python
```

It's also possible to write a standalone Python script without needing to set up a whole project like so:

```python
#!/usr/bin/env -S uv run --script
# /// script
# requires-python = ">=3.10"
# dependencies = [
#     "polymarket-clob",
# ]
# ///

from polymarket_clob import PolymarketClob

sdk = PolymarketClob(
  # SDK arguments
)

# Rest of script here...
```

Once that is saved to a file, you can run it with `uv run script.py` where
`script.py` can be replaced with the actual file name.
<!-- End SDK Installation [installation] -->

<!-- Start IDE Support [idesupport] -->
## IDE Support

### PyCharm

Generally, the SDK will work well with most IDEs out of the box. However, when using PyCharm, you can enjoy much better integration with Pydantic by installing an additional plugin.

- [PyCharm Pydantic Plugin](https://docs.pydantic.dev/latest/integrations/pycharm/)
<!-- End IDE Support [idesupport] -->

<!-- Start SDK Example Usage [usage] -->
## SDK Example Usage

### Example

```python
# Synchronous Example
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

</br>

The same SDK client can also be used to make asynchronous requests by importing asyncio.

```python
# Asynchronous Example
import asyncio
import os
from polymarket_clob import PolymarketClob, models

async def main():

    async with PolymarketClob(
        security=models.Security(
            poly_api_key=os.getenv("POLYMARKETCLOB_POLY_API_KEY", ""),
            poly_address=os.getenv("POLYMARKETCLOB_POLY_ADDRESS", ""),
            poly_signature=os.getenv("POLYMARKETCLOB_POLY_SIGNATURE", ""),
            poly_passphrase=os.getenv("POLYMARKETCLOB_POLY_PASSPHRASE", ""),
            poly_timestamp=os.getenv("POLYMARKETCLOB_POLY_TIMESTAMP", ""),
        ),
    ) as pc_client:

        res = await pc_client.trade.post_order_async(order={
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

asyncio.run(main())
```
<!-- End SDK Example Usage [usage] -->

<!-- Start Authentication [security] -->
## Authentication

### Per-Client Security Schemes

This SDK supports the following security schemes globally:

| Name              | Type   | Scheme  | Environment Variable             |
| ----------------- | ------ | ------- | -------------------------------- |
| `poly_api_key`    | apiKey | API key | `POLYMARKETCLOB_POLY_API_KEY`    |
| `poly_address`    | apiKey | API key | `POLYMARKETCLOB_POLY_ADDRESS`    |
| `poly_signature`  | apiKey | API key | `POLYMARKETCLOB_POLY_SIGNATURE`  |
| `poly_passphrase` | apiKey | API key | `POLYMARKETCLOB_POLY_PASSPHRASE` |
| `poly_timestamp`  | apiKey | API key | `POLYMARKETCLOB_POLY_TIMESTAMP`  |

You can set the security parameters through the `security` optional parameter when initializing the SDK client instance. The selected scheme will be used by default to authenticate with the API for all operations that support it. For example:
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

### Per-Operation Security Schemes

Some operations in this SDK require the security scheme to be specified at the request level. For example:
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
<!-- End Authentication [security] -->

<!-- Start Available Resources and Operations [operations] -->
## Available Resources and Operations

<details open>
<summary>Available methods</summary>

### [Account](docs/sdks/account/README.md)

* [create_api_key](docs/sdks/account/README.md#create_api_key) - Create API key
* [delete_api_key](docs/sdks/account/README.md#delete_api_key) - Delete API key
* [get_api_keys](docs/sdks/account/README.md#get_api_keys) - Get API keys
* [derive_api_key](docs/sdks/account/README.md#derive_api_key) - Derive API key
* [get_balance_allowance](docs/sdks/account/README.md#get_balance_allowance) - Get balance and allowance
* [update_balance_allowance](docs/sdks/account/README.md#update_balance_allowance) - Update balance and allowance
* [get_update_balance_allowance](docs/sdks/account/README.md#get_update_balance_allowance) - Update balance and allowance
* [get_closed_only_mode](docs/sdks/account/README.md#get_closed_only_mode) - Get closed-only mode status
* [get_builder_api_keys](docs/sdks/account/README.md#get_builder_api_keys) - Get builder API keys
* [create_builder_api_key](docs/sdks/account/README.md#create_builder_api_key) - Create builder API key
* [revoke_builder_api_key](docs/sdks/account/README.md#revoke_builder_api_key) - Revoke builder API key

### [Data](docs/sdks/data/README.md)

* [get_time](docs/sdks/data/README.md#get_time) - Get server time
* [get_midpoint](docs/sdks/data/README.md#get_midpoint) - Get midpoint price

### [MarketData](docs/sdks/marketdata/README.md)

* [get_midpoints_get](docs/sdks/marketdata/README.md#get_midpoints_get) - Get midpoint prices (query parameters)
* [get_midpoints_post](docs/sdks/marketdata/README.md#get_midpoints_post) - Get midpoint prices (request body)
* [get_spread](docs/sdks/marketdata/README.md#get_spread) - Get spread
* [get_spreads](docs/sdks/marketdata/README.md#get_spreads) - Get spreads
* [get_last_trade_price](docs/sdks/marketdata/README.md#get_last_trade_price) - Get last trade price
* [get_last_trades_prices_get](docs/sdks/marketdata/README.md#get_last_trades_prices_get) - Get last trade prices (query parameters)
* [get_last_trades_prices_post](docs/sdks/marketdata/README.md#get_last_trades_prices_post) - Get last trade prices (request body)
* [get_fee_rate](docs/sdks/marketdata/README.md#get_fee_rate) - Get fee rate
* [get_fee_rate_by_path](docs/sdks/marketdata/README.md#get_fee_rate_by_path) - Get fee rate by path parameter
* [get_tick_size](docs/sdks/marketdata/README.md#get_tick_size) - Get tick size
* [get_tick_size_by_path](docs/sdks/marketdata/README.md#get_tick_size_by_path) - Get tick size by path parameter
* [get_neg_risk](docs/sdks/marketdata/README.md#get_neg_risk) - Get negative risk flag
* [get_neg_risk_by_path](docs/sdks/marketdata/README.md#get_neg_risk_by_path) - Get negative risk flag by path parameter
* [get_price](docs/sdks/marketdata/README.md#get_price) - Get market price
* [get_prices_get](docs/sdks/marketdata/README.md#get_prices_get) - Get market prices (query parameters)
* [get_prices_post](docs/sdks/marketdata/README.md#get_prices_post) - Get market prices (request body)
* [get_book](docs/sdks/marketdata/README.md#get_book) - Get order book
* [get_books_get](docs/sdks/marketdata/README.md#get_books_get) - Get order books (query parameters)
* [get_books_post](docs/sdks/marketdata/README.md#get_books_post) - Get order books (request body)

### [Markets](docs/sdks/markets/README.md)

* [get_simplified_markets](docs/sdks/markets/README.md#get_simplified_markets) - Get simplified markets
* [get_sampling_markets](docs/sdks/markets/README.md#get_sampling_markets) - Get sampling markets
* [get_sampling_simplified_markets](docs/sdks/markets/README.md#get_sampling_simplified_markets) - Get sampling simplified markets
* [get_clob_market_info](docs/sdks/markets/README.md#get_clob_market_info) - Get CLOB market info
* [get_market_by_token](docs/sdks/markets/README.md#get_market_by_token) - Get market by token
* [get_markets_live_activity](docs/sdks/markets/README.md#get_markets_live_activity) - Get live activity markets by condition IDs
* [get_market_live_activity](docs/sdks/markets/README.md#get_market_live_activity) - Get live activity market by condition ID
* [get_prices_history](docs/sdks/markets/README.md#get_prices_history) - Get prices history
* [get_batch_prices_history](docs/sdks/markets/README.md#get_batch_prices_history) - Get batch prices history

### [Notifications](docs/sdks/notifications/README.md)

* [get_notifications](docs/sdks/notifications/README.md#get_notifications) - Get notifications
* [drop_notifications](docs/sdks/notifications/README.md#drop_notifications) - Mark notifications as read

### [Rebates](docs/sdks/rebates/README.md)

* [get_current_rebated_fees](docs/sdks/rebates/README.md#get_current_rebated_fees) - Get current rebated fees for a maker

### [Rewards](docs/sdks/rewardssdk/README.md)

* [get_earnings_for_user_for_day](docs/sdks/rewardssdk/README.md#get_earnings_for_user_for_day) - Get earnings for user by date
* [get_total_earnings_for_user_for_day](docs/sdks/rewardssdk/README.md#get_total_earnings_for_user_for_day) - Get total earnings for user by date
* [get_reward_percentages_for_user](docs/sdks/rewardssdk/README.md#get_reward_percentages_for_user) - Get reward percentages for user
* [get_user_earnings_and_markets_config](docs/sdks/rewardssdk/README.md#get_user_earnings_and_markets_config) - Get user earnings and markets configuration
* [get_current_rewards](docs/sdks/rewardssdk/README.md#get_current_rewards) - Get current active rewards configurations
* [get_raw_rewards_for_market](docs/sdks/rewardssdk/README.md#get_raw_rewards_for_market) - Get raw rewards for a specific market
* [get_multi_markets](docs/sdks/rewardssdk/README.md#get_multi_markets) - Get multiple markets with rewards

### [Trade](docs/sdks/tradesdk/README.md)

* [post_order](docs/sdks/tradesdk/README.md#post_order) - Post a new order
* [cancel_order](docs/sdks/tradesdk/README.md#cancel_order) - Cancel single order
* [post_orders](docs/sdks/tradesdk/README.md#post_orders) - Post multiple orders
* [cancel_orders](docs/sdks/tradesdk/README.md#cancel_orders) - Cancel multiple orders
* [get_orders](docs/sdks/tradesdk/README.md#get_orders) - Get user orders
* [get_order](docs/sdks/tradesdk/README.md#get_order) - Get single order by ID
* [cancel_all_orders](docs/sdks/tradesdk/README.md#cancel_all_orders) - Cancel all orders
* [cancel_market_orders](docs/sdks/tradesdk/README.md#cancel_market_orders) - Cancel orders for a market
* [send_heartbeat](docs/sdks/tradesdk/README.md#send_heartbeat) - Send heartbeat
* [send_heartbeat_v1](docs/sdks/tradesdk/README.md#send_heartbeat_v1) - Send heartbeat (v1)
* [get_order_scoring](docs/sdks/tradesdk/README.md#get_order_scoring) - Get order scoring status
* [get_orders_scoring](docs/sdks/tradesdk/README.md#get_orders_scoring) - Get scoring status for multiple orders
* [post_orders_scoring](docs/sdks/tradesdk/README.md#post_orders_scoring) - Get scoring status for multiple orders (POST)
* [get_trades](docs/sdks/tradesdk/README.md#get_trades) - Get trades
* [get_builder_trades](docs/sdks/tradesdk/README.md#get_builder_trades) - Get builder trades

</details>
<!-- End Available Resources and Operations [operations] -->

<!-- Start Retries [retries] -->
## Retries

Some of the endpoints in this SDK support retries. If you use the SDK without any configuration, it will fall back to the default retry strategy provided by the API. However, the default retry strategy can be overridden on a per-operation basis, or across the entire SDK.

To change the default retry strategy for a single API call, simply provide a `RetryConfig` object to the call:
```python
import os
from polymarket_clob import PolymarketClob, models
from polymarket_clob.utils import BackoffStrategy, RetryConfig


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
    }, owner="f4f247b7-4ac7-ff29-a152-04fda0a8755a", order_type="GTC", defer_exec=False,
        RetryConfig("backoff", BackoffStrategy(1, 50, 1.1, 100), False))

    # Handle response
    print(res)

```

If you'd like to override the default retry strategy for all operations that support retries, you can use the `retry_config` optional parameter when initializing the SDK:
```python
import os
from polymarket_clob import PolymarketClob, models
from polymarket_clob.utils import BackoffStrategy, RetryConfig


with PolymarketClob(
    retry_config=RetryConfig("backoff", BackoffStrategy(1, 50, 1.1, 100), False),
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
<!-- End Retries [retries] -->

<!-- Start Error Handling [errors] -->
## Error Handling

[`PolymarketClobError`](./src/polymarket_clob/errors/polymarketcloberror.py) is the base class for all HTTP error responses. It has the following properties:

| Property           | Type             | Description                                                                             |
| ------------------ | ---------------- | --------------------------------------------------------------------------------------- |
| `err.message`      | `str`            | Error message                                                                           |
| `err.status_code`  | `int`            | HTTP response status code eg `404`                                                      |
| `err.headers`      | `httpx.Headers`  | HTTP response headers                                                                   |
| `err.body`         | `str`            | HTTP body. Can be empty string if no body is returned.                                  |
| `err.raw_response` | `httpx.Response` | Raw HTTP response                                                                       |
| `err.data`         |                  | Optional. Some errors may contain structured data. [See Error Classes](#error-classes). |

### Example
```python
import os
from polymarket_clob import PolymarketClob, errors, models


with PolymarketClob(
    security=models.Security(
        poly_api_key=os.getenv("POLYMARKETCLOB_POLY_API_KEY", ""),
        poly_address=os.getenv("POLYMARKETCLOB_POLY_ADDRESS", ""),
        poly_signature=os.getenv("POLYMARKETCLOB_POLY_SIGNATURE", ""),
        poly_passphrase=os.getenv("POLYMARKETCLOB_POLY_PASSPHRASE", ""),
        poly_timestamp=os.getenv("POLYMARKETCLOB_POLY_TIMESTAMP", ""),
    ),
) as pc_client:
    res = None
    try:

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


    except errors.PolymarketClobError as e:
        # The base class for HTTP error responses
        print(e.message)
        print(e.status_code)
        print(e.body)
        print(e.headers)
        print(e.raw_response)

        # Depending on the method different errors may be thrown
        if isinstance(e, errors.ErrorResponse):
            print(e.data.error)  # str
```

### Error Classes
**Primary errors:**
* [`PolymarketClobError`](./src/polymarket_clob/errors/polymarketcloberror.py): The base class for HTTP error responses.
  * [`ErrorResponse`](./src/polymarket_clob/errors/errorresponse.py): *

<details><summary>Less common errors (6)</summary>

<br />

**Network errors:**
* [`httpx.RequestError`](https://www.python-httpx.org/exceptions/#httpx.RequestError): Base class for request errors.
    * [`httpx.ConnectError`](https://www.python-httpx.org/exceptions/#httpx.ConnectError): HTTP client was unable to make a request to a server.
    * [`httpx.TimeoutException`](https://www.python-httpx.org/exceptions/#httpx.TimeoutException): HTTP request timed out.


**Inherit from [`PolymarketClobError`](./src/polymarket_clob/errors/polymarketcloberror.py)**:
* [`HeartbeatErrorResponse`](./src/polymarket_clob/errors/heartbeaterrorresponse.py): Error response when heartbeat ID doesn't match. Status code `400`. Applicable to 1 of 66 methods.*
* [`ResponseValidationError`](./src/polymarket_clob/errors/responsevalidationerror.py): Type mismatch between the response data and the expected Pydantic model. Provides access to the Pydantic validation error via the `cause` attribute.

</details>

\* Check [the method documentation](#available-resources-and-operations) to see if the error is applicable.
<!-- End Error Handling [errors] -->

<!-- Start Server Selection [server] -->
## Server Selection

### Select Server by Index

You can override the default server globally by passing a server index to the `server_idx: int` optional parameter when initializing the SDK client instance. The selected server will then be used as the default on the operations that use it. This table lists the indexes associated with the available servers:

| #   | Server                                | Description         |
| --- | ------------------------------------- | ------------------- |
| 0   | `https://clob.polymarket.com`         | Production CLOB API |
| 1   | `https://clob-staging.polymarket.com` | Staging CLOB API    |

#### Example

```python
import os
from polymarket_clob import PolymarketClob, models


with PolymarketClob(
    server_idx=0,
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

### Override Server URL Per-Client

The default server can also be overridden globally by passing a URL to the `server_url: str` optional parameter when initializing the SDK client instance. For example:
```python
import os
from polymarket_clob import PolymarketClob, models


with PolymarketClob(
    server_url="https://clob-staging.polymarket.com",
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
<!-- End Server Selection [server] -->

<!-- Start Custom HTTP Client [http-client] -->
## Custom HTTP Client

The Python SDK makes API calls using the [httpx](https://www.python-httpx.org/) HTTP library.  In order to provide a convenient way to configure timeouts, cookies, proxies, custom headers, and other low-level configuration, you can initialize the SDK client with your own HTTP client instance.
Depending on whether you are using the sync or async version of the SDK, you can pass an instance of `HttpClient` or `AsyncHttpClient` respectively, which are Protocol's ensuring that the client has the necessary methods to make API calls.
This allows you to wrap the client with your own custom logic, such as adding custom headers, logging, or error handling, or you can just pass an instance of `httpx.Client` or `httpx.AsyncClient` directly.

For example, you could specify a header for every request that this sdk makes as follows:
```python
from polymarket_clob import PolymarketClob
import httpx

http_client = httpx.Client(headers={"x-custom-header": "someValue"})
s = PolymarketClob(client=http_client)
```

or you could wrap the client with your own custom logic:
```python
from polymarket_clob import PolymarketClob
from polymarket_clob.httpclient import AsyncHttpClient
import httpx

class CustomClient(AsyncHttpClient):
    client: AsyncHttpClient

    def __init__(self, client: AsyncHttpClient):
        self.client = client

    async def send(
        self,
        request: httpx.Request,
        *,
        stream: bool = False,
        auth: Union[
            httpx._types.AuthTypes, httpx._client.UseClientDefault, None
        ] = httpx.USE_CLIENT_DEFAULT,
        follow_redirects: Union[
            bool, httpx._client.UseClientDefault
        ] = httpx.USE_CLIENT_DEFAULT,
    ) -> httpx.Response:
        request.headers["Client-Level-Header"] = "added by client"

        return await self.client.send(
            request, stream=stream, auth=auth, follow_redirects=follow_redirects
        )

    def build_request(
        self,
        method: str,
        url: httpx._types.URLTypes,
        *,
        content: Optional[httpx._types.RequestContent] = None,
        data: Optional[httpx._types.RequestData] = None,
        files: Optional[httpx._types.RequestFiles] = None,
        json: Optional[Any] = None,
        params: Optional[httpx._types.QueryParamTypes] = None,
        headers: Optional[httpx._types.HeaderTypes] = None,
        cookies: Optional[httpx._types.CookieTypes] = None,
        timeout: Union[
            httpx._types.TimeoutTypes, httpx._client.UseClientDefault
        ] = httpx.USE_CLIENT_DEFAULT,
        extensions: Optional[httpx._types.RequestExtensions] = None,
    ) -> httpx.Request:
        return self.client.build_request(
            method,
            url,
            content=content,
            data=data,
            files=files,
            json=json,
            params=params,
            headers=headers,
            cookies=cookies,
            timeout=timeout,
            extensions=extensions,
        )

s = PolymarketClob(async_client=CustomClient(httpx.AsyncClient()))
```
<!-- End Custom HTTP Client [http-client] -->

<!-- Start Resource Management [resource-management] -->
## Resource Management

The `PolymarketClob` class implements the context manager protocol and registers a finalizer function to close the underlying sync and async HTTPX clients it uses under the hood. This will close HTTP connections, release memory and free up other resources held by the SDK. In short-lived Python programs and notebooks that make a few SDK method calls, resource management may not be a concern. However, in longer-lived programs, it is beneficial to create a single SDK instance via a [context manager][context-manager] and reuse it across the application.

[context-manager]: https://docs.python.org/3/reference/datamodel.html#context-managers

```python
import os
from polymarket_clob import PolymarketClob, models
def main():

    with PolymarketClob(
        security=models.Security(
            poly_api_key=os.getenv("POLYMARKETCLOB_POLY_API_KEY", ""),
            poly_address=os.getenv("POLYMARKETCLOB_POLY_ADDRESS", ""),
            poly_signature=os.getenv("POLYMARKETCLOB_POLY_SIGNATURE", ""),
            poly_passphrase=os.getenv("POLYMARKETCLOB_POLY_PASSPHRASE", ""),
            poly_timestamp=os.getenv("POLYMARKETCLOB_POLY_TIMESTAMP", ""),
        ),
    ) as pc_client:
        # Rest of application here...


# Or when using async:
async def amain():

    async with PolymarketClob(
        security=models.Security(
            poly_api_key=os.getenv("POLYMARKETCLOB_POLY_API_KEY", ""),
            poly_address=os.getenv("POLYMARKETCLOB_POLY_ADDRESS", ""),
            poly_signature=os.getenv("POLYMARKETCLOB_POLY_SIGNATURE", ""),
            poly_passphrase=os.getenv("POLYMARKETCLOB_POLY_PASSPHRASE", ""),
            poly_timestamp=os.getenv("POLYMARKETCLOB_POLY_TIMESTAMP", ""),
        ),
    ) as pc_client:
        # Rest of application here...
```
<!-- End Resource Management [resource-management] -->

<!-- Start Debugging [debug] -->
## Debugging

You can setup your SDK to emit debug logs for SDK requests and responses.

You can pass your own logger class directly into your SDK.
```python
from polymarket_clob import PolymarketClob
import logging

logging.basicConfig(level=logging.DEBUG)
s = PolymarketClob(debug_logger=logging.getLogger("polymarket_clob"))
```

You can also enable a default debug logger by setting an environment variable `POLYMARKETCLOB_DEBUG` to true.
<!-- End Debugging [debug] -->

<!-- Placeholder for Future Speakeasy SDK Sections -->

# Development

## Maturity

This SDK is in beta, and there may be breaking changes between versions without a major version update. Therefore, we recommend pinning usage
to a specific package version. This way, you can install the same version each time without breaking changes unless you are intentionally
looking for the latest version.

## Contributions

While we value open-source contributions to this SDK, this library is generated programmatically. Any manual changes added to internal files will be overwritten on the next generation. 
We look forward to hearing your feedback. Feel free to open a PR or an issue with a proof of concept and we'll do our best to include it in a future release. 

### SDK Created by [Speakeasy](https://www.speakeasy.com/?utm_source=polymarket-clob&utm_campaign=python)
