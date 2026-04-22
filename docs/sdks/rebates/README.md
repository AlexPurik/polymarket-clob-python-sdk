# Rebates

## Overview

Maker rebate endpoints

### Available Operations

* [get_current_rebated_fees](#get_current_rebated_fees) - Get current rebated fees for a maker

## get_current_rebated_fees

Returns the current rebated fees for a maker address on a given date.

Each entry includes the condition ID, asset address, and the USDC amount rebated.

This endpoint does not require authentication.


### Example Usage

<!-- UsageSnippet language="python" operationID="getCurrentRebatedFees" method="get" path="/rebates/current" -->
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

    res = pc_client.rebates.get_current_rebated_fees(date_=date.fromisoformat("2026-02-27"), maker_address="0xFeA4cB3dD4ca7CefD3368653B7D6FF9BcDFca604")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                    | Type                                                                         | Required                                                                     | Description                                                                  | Example                                                                      |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `date_`                                                                      | [datetime](https://docs.python.org/3/library/datetime.html#datetime-objects) | :heavy_check_mark:                                                           | Date in YYYY-MM-DD format                                                    | 2026-02-27                                                                   |
| `maker_address`                                                              | *str*                                                                        | :heavy_check_mark:                                                           | Ethereum address of the maker                                                | 0xFeA4cB3dD4ca7CefD3368653B7D6FF9BcDFca604                                   |
| `retries`                                                                    | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)             | :heavy_minus_sign:                                                           | Configuration to override the default retry behavior of the client.          |                                                                              |

### Response

**[List[models.RebatedFees]](../../models/.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400                               | application/json                  |
| errors.ErrorResponse              | 500                               | application/json                  |
| errors.PolymarketClobDefaultError | 4XX, 5XX                          | \*/\*                             |