# CurrentReward

Current active reward configuration for a market


## Fields

| Field                                                                | Type                                                                 | Required                                                             | Description                                                          |
| -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `condition_id`                                                       | *str*                                                                | :heavy_check_mark:                                                   | Condition ID of the market                                           |
| `rewards_max_spread`                                                 | *Optional[float]*                                                    | :heavy_minus_sign:                                                   | Maximum spread for rewards eligibility                               |
| `rewards_min_size`                                                   | *Optional[float]*                                                    | :heavy_minus_sign:                                                   | Minimum order size for rewards eligibility                           |
| `rewards_config`                                                     | List[[models.CurrentRewardConfig](../models/currentrewardconfig.md)] | :heavy_minus_sign:                                                   | N/A                                                                  |
| `sponsored_daily_rate`                                               | *Optional[float]*                                                    | :heavy_minus_sign:                                                   | Sponsored daily rate (omitted when zero)                             |
| `sponsors_count`                                                     | *Optional[int]*                                                      | :heavy_minus_sign:                                                   | Number of sponsors (omitted when zero)                               |
| `native_daily_rate`                                                  | *Optional[float]*                                                    | :heavy_minus_sign:                                                   | Computed native daily rate excluding sponsors (omitted when zero)    |
| `total_daily_rate`                                                   | *Optional[float]*                                                    | :heavy_minus_sign:                                                   | Computed total daily rate including sponsors (omitted when zero)     |