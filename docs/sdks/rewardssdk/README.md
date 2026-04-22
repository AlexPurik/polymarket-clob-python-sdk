# Rewards

## Overview

Rewards and earnings endpoints

### Available Operations

* [get_earnings_for_user_for_day](#get_earnings_for_user_for_day) - Get earnings for user by date
* [get_total_earnings_for_user_for_day](#get_total_earnings_for_user_for_day) - Get total earnings for user by date
* [get_reward_percentages_for_user](#get_reward_percentages_for_user) - Get reward percentages for user
* [get_user_earnings_and_markets_config](#get_user_earnings_and_markets_config) - Get user earnings and markets configuration
* [get_current_rewards](#get_current_rewards) - Get current active rewards configurations
* [get_raw_rewards_for_market](#get_raw_rewards_for_market) - Get raw rewards for a specific market
* [get_multi_markets](#get_multi_markets) - Get multiple markets with rewards

## get_earnings_for_user_for_day

Returns an array of user earnings per market for a provided day.

Requires CLOB L2 Auth headers.

Results are paginated (100 items per page). Use next_cursor to fetch subsequent pages.
A next_cursor value of "LTE=" indicates the last page.


### Example Usage

<!-- UsageSnippet language="python" operationID="getEarningsForUserForDay" method="get" path="/rewards/user" -->
```python
from datetime import date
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

    res = pc_client.rewards.get_earnings_for_user_for_day(date_=date.fromisoformat("2024-03-26"), maker_address="0xFeA4cB3dD4ca7CefD3368653B7D6FF9BcDFca604", sponsored=False)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                          | Type                                                                                                               | Required                                                                                                           | Description                                                                                                        | Example                                                                                                            |
| ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| `date_`                                                                                                            | [datetime](https://docs.python.org/3/library/datetime.html#datetime-objects)                                       | :heavy_check_mark:                                                                                                 | Date in YYYY-MM-DD format                                                                                          | 2024-03-26                                                                                                         |
| `signature_type`                                                                                                   | [Optional[models.GetEarningsForUserForDaySignatureType]](../../models/getearningsforuserfordaysignaturetype.md)    | :heavy_minus_sign:                                                                                                 | Signature type for address derivation (required for API KEY auth):<br/>- 0: EOA<br/>- 1: POLY_PROXY<br/>- 2: POLY_GNOSIS_SAFE<br/> |                                                                                                                    |
| `maker_address`                                                                                                    | *Optional[str]*                                                                                                    | :heavy_minus_sign:                                                                                                 | Maker address to query earnings for                                                                                | 0xFeA4cB3dD4ca7CefD3368653B7D6FF9BcDFca604                                                                         |
| `sponsored`                                                                                                        | *Optional[bool]*                                                                                                   | :heavy_minus_sign:                                                                                                 | If true, returns sponsored-only earnings                                                                           |                                                                                                                    |
| `next_cursor`                                                                                                      | *Optional[str]*                                                                                                    | :heavy_minus_sign:                                                                                                 | Pagination cursor from previous response                                                                           |                                                                                                                    |
| `retries`                                                                                                          | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                   | :heavy_minus_sign:                                                                                                 | Configuration to override the default retry behavior of the client.                                                |                                                                                                                    |

### Response

**[models.PaginatedUserEarnings](../../models/paginateduserearnings.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400, 401                          | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_total_earnings_for_user_for_day

Returns the summed total rewards earnings for a user on a provided day,
grouped by asset address.

Requires CLOB L2 Auth headers.


### Example Usage

<!-- UsageSnippet language="python" operationID="getTotalEarningsForUserForDay" method="get" path="/rewards/user/total" -->
```python
from datetime import date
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

    res = pc_client.rewards.get_total_earnings_for_user_for_day(date_=date.fromisoformat("2024-03-26"), maker_address="0xFeA4cB3dD4ca7CefD3368653B7D6FF9BcDFca604", sponsored=False)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                                 | Type                                                                                                                      | Required                                                                                                                  | Description                                                                                                               | Example                                                                                                                   |
| ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `date_`                                                                                                                   | [datetime](https://docs.python.org/3/library/datetime.html#datetime-objects)                                              | :heavy_check_mark:                                                                                                        | Date in YYYY-MM-DD format                                                                                                 | 2024-03-26                                                                                                                |
| `signature_type`                                                                                                          | [Optional[models.GetTotalEarningsForUserForDaySignatureType]](../../models/gettotalearningsforuserfordaysignaturetype.md) | :heavy_minus_sign:                                                                                                        | Signature type for address derivation (required for API KEY auth):<br/>- 0: EOA<br/>- 1: POLY_PROXY<br/>- 2: POLY_GNOSIS_SAFE<br/> |                                                                                                                           |
| `maker_address`                                                                                                           | *Optional[str]*                                                                                                           | :heavy_minus_sign:                                                                                                        | Maker address to query earnings for                                                                                       | 0xFeA4cB3dD4ca7CefD3368653B7D6FF9BcDFca604                                                                                |
| `sponsored`                                                                                                               | *Optional[bool]*                                                                                                          | :heavy_minus_sign:                                                                                                        | If true, aggregates both native and sponsored earnings                                                                    |                                                                                                                           |
| `retries`                                                                                                                 | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                          | :heavy_minus_sign:                                                                                                        | Configuration to override the default retry behavior of the client.                                                       |                                                                                                                           |

### Response

**[List[models.TotalUserEarning]](../../models/.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400, 401                          | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_reward_percentages_for_user

Returns the real-time percentages of rewards that a user is earning per market.

The response is a map of condition_id to the percentage of total rewards
the user is currently earning in that market.

Requires CLOB L2 Auth headers.


### Example Usage

<!-- UsageSnippet language="python" operationID="getRewardPercentagesForUser" method="get" path="/rewards/user/percentages" -->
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

    res = pc_client.rewards.get_reward_percentages_for_user(maker_address="0xFeA4cB3dD4ca7CefD3368653B7D6FF9BcDFca604")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                             | Type                                                                                                                  | Required                                                                                                              | Description                                                                                                           | Example                                                                                                               |
| --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `signature_type`                                                                                                      | [Optional[models.GetRewardPercentagesForUserSignatureType]](../../models/getrewardpercentagesforusersignaturetype.md) | :heavy_minus_sign:                                                                                                    | Signature type for address derivation (required for API KEY auth):<br/>- 0: EOA<br/>- 1: POLY_PROXY<br/>- 2: POLY_GNOSIS_SAFE<br/> |                                                                                                                       |
| `maker_address`                                                                                                       | *Optional[str]*                                                                                                       | :heavy_minus_sign:                                                                                                    | Maker address to query percentages for                                                                                | 0xFeA4cB3dD4ca7CefD3368653B7D6FF9BcDFca604                                                                            |
| `retries`                                                                                                             | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                      | :heavy_minus_sign:                                                                                                    | Configuration to override the default retry behavior of the client.                                                   |                                                                                                                       |

### Response

**[Dict[str, float]](../../models/.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400, 401                          | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_user_earnings_and_markets_config

Returns an array of current rewards including user earnings and live percentages
per market for a provided day.

Results are paginated (100 items per page by default, max 500). Use next_cursor to fetch subsequent pages.
A next_cursor value of "LTE=" indicates the last page.

Requires CLOB L2 Auth headers.

Optional features:
- Search by question/description using the `q` parameter
- Filter by tag slugs using `tag_slug` parameter (multiple values are OR'ed)
- Filter by favorite markets using `favorite_markets=true`
- Sort by various fields using `order_by` and `position` parameters


### Example Usage

<!-- UsageSnippet language="python" operationID="getUserEarningsAndMarketsConfig" method="get" path="/rewards/user/markets" -->
```python
from datetime import date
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

    res = pc_client.rewards.get_user_earnings_and_markets_config(date_=date.fromisoformat("2024-03-26"), maker_address="0xFeA4cB3dD4ca7CefD3368653B7D6FF9BcDFca604", sponsored=False, page_size=100, favorite_markets=False, no_competition=False, only_mergeable=False, only_open_orders=False, only_open_positions=False)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                                     | Type                                                                                                                          | Required                                                                                                                      | Description                                                                                                                   | Example                                                                                                                       |
| ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `date_`                                                                                                                       | [datetime](https://docs.python.org/3/library/datetime.html#datetime-objects)                                                  | :heavy_minus_sign:                                                                                                            | Date in YYYY-MM-DD format. Defaults to current date if not provided.                                                          | 2024-03-26                                                                                                                    |
| `signature_type`                                                                                                              | [Optional[models.GetUserEarningsAndMarketsConfigSignatureType]](../../models/getuserearningsandmarketsconfigsignaturetype.md) | :heavy_minus_sign:                                                                                                            | Signature type for address derivation (required for API KEY auth):<br/>- 0: EOA<br/>- 1: POLY_PROXY<br/>- 2: POLY_GNOSIS_SAFE<br/> |                                                                                                                               |
| `maker_address`                                                                                                               | *Optional[str]*                                                                                                               | :heavy_minus_sign:                                                                                                            | Maker address to query data for                                                                                               | 0xFeA4cB3dD4ca7CefD3368653B7D6FF9BcDFca604                                                                                    |
| `sponsored`                                                                                                                   | *Optional[bool]*                                                                                                              | :heavy_minus_sign:                                                                                                            | If true, returns sponsored reward earnings                                                                                    |                                                                                                                               |
| `next_cursor`                                                                                                                 | *Optional[str]*                                                                                                               | :heavy_minus_sign:                                                                                                            | Pagination cursor from previous response                                                                                      |                                                                                                                               |
| `page_size`                                                                                                                   | *Optional[int]*                                                                                                               | :heavy_minus_sign:                                                                                                            | Number of items per page (max 500, values above are capped)                                                                   |                                                                                                                               |
| `q`                                                                                                                           | *Optional[str]*                                                                                                               | :heavy_minus_sign:                                                                                                            | Search query to filter markets by question/description                                                                        |                                                                                                                               |
| `tag_slug`                                                                                                                    | *Optional[str]*                                                                                                               | :heavy_minus_sign:                                                                                                            | Filter by tag slug (can be repeated for OR logic)                                                                             |                                                                                                                               |
| `favorite_markets`                                                                                                            | *Optional[bool]*                                                                                                              | :heavy_minus_sign:                                                                                                            | If true, only show markets favorited by the user (requires auth)                                                              |                                                                                                                               |
| `no_competition`                                                                                                              | *Optional[bool]*                                                                                                              | :heavy_minus_sign:                                                                                                            | Filter for markets with no competition                                                                                        |                                                                                                                               |
| `only_mergeable`                                                                                                              | *Optional[bool]*                                                                                                              | :heavy_minus_sign:                                                                                                            | Filter for only mergeable markets                                                                                             |                                                                                                                               |
| `only_open_orders`                                                                                                            | *Optional[bool]*                                                                                                              | :heavy_minus_sign:                                                                                                            | Filter for markets where user has open orders                                                                                 |                                                                                                                               |
| `only_open_positions`                                                                                                         | *Optional[bool]*                                                                                                              | :heavy_minus_sign:                                                                                                            | Filter for markets where user has open positions                                                                              |                                                                                                                               |
| `order_by`                                                                                                                    | [Optional[models.GetUserEarningsAndMarketsConfigOrderBy]](../../models/getuserearningsandmarketsconfigorderby.md)             | :heavy_minus_sign:                                                                                                            | Field to sort by                                                                                                              |                                                                                                                               |
| `position`                                                                                                                    | [Optional[models.GetUserEarningsAndMarketsConfigPosition]](../../models/getuserearningsandmarketsconfigposition.md)           | :heavy_minus_sign:                                                                                                            | Sort direction                                                                                                                |                                                                                                                               |
| `retries`                                                                                                                     | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                              | :heavy_minus_sign:                                                                                                            | Configuration to override the default retry behavior of the client.                                                           |                                                                                                                               |

### Response

**[models.PaginatedUserRewardsMarkets](../../models/paginateduserrewardsmarkets.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400, 401                          | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_current_rewards

Returns all current active rewards configurations grouped by market.

When `sponsored=true`, returns sponsored reward configurations instead.

Results are paginated (500 items per page). Use next_cursor to fetch subsequent pages.
A next_cursor value of "LTE=" indicates the last page.


### Example Usage

<!-- UsageSnippet language="python" operationID="getCurrentRewards" method="get" path="/rewards/markets/current" -->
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

    res = pc_client.rewards.get_current_rewards(sponsored=False)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                 | Type                                                                      | Required                                                                  | Description                                                               |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `sponsored`                                                               | *Optional[bool]*                                                          | :heavy_minus_sign:                                                        | If true, returns sponsored reward configurations instead of standard ones |
| `next_cursor`                                                             | *Optional[str]*                                                           | :heavy_minus_sign:                                                        | Pagination cursor from previous response                                  |
| `retries`                                                                 | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)          | :heavy_minus_sign:                                                        | Configuration to override the default retry behavior of the client.       |

### Response

**[models.PaginatedCurrentReward](../../models/paginatedcurrentreward.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400                               | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_raw_rewards_for_market

Returns an array of present and future rewards configured on a market.

When `sponsored=true`, sponsored daily rates are folded into each config's
`rate_per_day` .

Results are paginated (100 items per page). Use next_cursor to fetch subsequent pages.
A next_cursor value of "LTE=" indicates the last page.


### Example Usage

<!-- UsageSnippet language="python" operationID="getRawRewardsForMarket" method="get" path="/rewards/markets/{condition_id}" -->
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

    res = pc_client.rewards.get_raw_rewards_for_market(condition_id="0xbd31dc8a20211944f6b70f31557f1001557b59905b7738480ca09bd4532f84af", sponsored=False)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                            | Type                                                                 | Required                                                             | Description                                                          | Example                                                              |
| -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `condition_id`                                                       | *str*                                                                | :heavy_check_mark:                                                   | The condition ID of the market                                       | 0xbd31dc8a20211944f6b70f31557f1001557b59905b7738480ca09bd4532f84af   |
| `sponsored`                                                          | *Optional[bool]*                                                     | :heavy_minus_sign:                                                   | If true, folds sponsored daily rates into each config's rate_per_day |                                                                      |
| `next_cursor`                                                        | *Optional[str]*                                                      | :heavy_minus_sign:                                                   | Pagination cursor from previous response                             |                                                                      |
| `retries`                                                            | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)     | :heavy_minus_sign:                                                   | Configuration to override the default retry behavior of the client.  |                                                                      |

### Response

**[models.PaginatedMarketReward](../../models/paginatedmarketreward.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400                               | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |

## get_multi_markets

Returns a list of active markets with their reward configurations.
Supports text search, tag filtering, numeric filters, and sorting.

Results are paginated (100 items per page by default). Use next_cursor to fetch subsequent pages.
A next_cursor value of "LTE=" indicates the last page.


### Example Usage

<!-- UsageSnippet language="python" operationID="getMultiMarkets" method="get" path="/rewards/markets/multi" -->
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

    res = pc_client.rewards.get_multi_markets(page_size=100)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                   | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `q`                                                                                         | *Optional[str]*                                                                             | :heavy_minus_sign:                                                                          | Text search on market question/description                                                  |
| `tag_slug`                                                                                  | *Optional[str]*                                                                             | :heavy_minus_sign:                                                                          | Filter by tag slug. Can be repeated for OR logic (e.g., ?tag_slug=sports&tag_slug=politics) |
| `event_id`                                                                                  | *Optional[str]*                                                                             | :heavy_minus_sign:                                                                          | Filter by event ID. Can be repeated for multiple events (e.g., ?event_id=100&event_id=200)  |
| `event_title`                                                                               | *Optional[str]*                                                                             | :heavy_minus_sign:                                                                          | Search event titles using case-insensitive pattern matching                                 |
| `order_by`                                                                                  | [Optional[models.GetMultiMarketsOrderBy]](../../models/getmultimarketsorderby.md)           | :heavy_minus_sign:                                                                          | Field to sort results by                                                                    |
| `position`                                                                                  | [Optional[models.GetMultiMarketsPosition]](../../models/getmultimarketsposition.md)         | :heavy_minus_sign:                                                                          | Sort direction                                                                              |
| `min_volume_24hr`                                                                           | *Optional[float]*                                                                           | :heavy_minus_sign:                                                                          | Minimum 24-hour volume filter                                                               |
| `max_volume_24hr`                                                                           | *Optional[float]*                                                                           | :heavy_minus_sign:                                                                          | Maximum 24-hour volume filter                                                               |
| `min_spread`                                                                                | *Optional[float]*                                                                           | :heavy_minus_sign:                                                                          | Minimum spread filter                                                                       |
| `max_spread`                                                                                | *Optional[float]*                                                                           | :heavy_minus_sign:                                                                          | Maximum spread filter                                                                       |
| `min_price`                                                                                 | *Optional[float]*                                                                           | :heavy_minus_sign:                                                                          | Minimum first token price filter                                                            |
| `max_price`                                                                                 | *Optional[float]*                                                                           | :heavy_minus_sign:                                                                          | Maximum first token price filter                                                            |
| `next_cursor`                                                                               | *Optional[str]*                                                                             | :heavy_minus_sign:                                                                          | Pagination cursor from previous response                                                    |
| `page_size`                                                                                 | *Optional[int]*                                                                             | :heavy_minus_sign:                                                                          | Number of items per page (max 500, values above are capped)                                 |
| `retries`                                                                                   | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                            | :heavy_minus_sign:                                                                          | Configuration to override the default retry behavior of the client.                         |

### Response

**[models.PaginatedMultiMarketInfo](../../models/paginatedmultimarketinfo.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400                               | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |