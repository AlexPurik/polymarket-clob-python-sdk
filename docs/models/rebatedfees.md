# RebatedFees

Rebated fees for a maker on a specific market and date


## Fields

| Field                                                              | Type                                                               | Required                                                           | Description                                                        | Example                                                            |
| ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| `date_`                                                            | *str*                                                              | :heavy_check_mark:                                                 | Date of the rebate (YYYY-MM-DD)                                    | 2026-02-27                                                         |
| `condition_id`                                                     | *str*                                                              | :heavy_check_mark:                                                 | Condition ID of the market                                         | 0xbd31dc8a20211944f6b70f31557f1001557b59905b7738480ca09bd4532f84af |
| `asset_address`                                                    | *str*                                                              | :heavy_check_mark:                                                 | Asset address (e.g. USDC contract)                                 | 0xC011a7E12a19f7B1f670d46F03B03f3342E82DFB                         |
| `maker_address`                                                    | *str*                                                              | :heavy_check_mark:                                                 | Maker's Ethereum address                                           | 0xFeA4cB3dD4ca7CefD3368653B7D6FF9BcDFca604                         |
| `rebated_fees_usdc`                                                | *str*                                                              | :heavy_check_mark:                                                 | Rebated fee amount in USDC                                         | 0.237519                                                           |