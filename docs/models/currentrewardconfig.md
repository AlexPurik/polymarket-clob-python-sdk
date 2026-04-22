# CurrentRewardConfig

Reward configuration entry for a current rewards market


## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `id`                                                                         | *Optional[int]*                                                              | :heavy_minus_sign:                                                           | Rewards config ID (always 0 on /rewards/markets/current)                     |
| `asset_address`                                                              | *str*                                                                        | :heavy_check_mark:                                                           | Address of the reward asset                                                  |
| `start_date`                                                                 | [datetime](https://docs.python.org/3/library/datetime.html#datetime-objects) | :heavy_check_mark:                                                           | Start date of the rewards period                                             |
| `end_date`                                                                   | [datetime](https://docs.python.org/3/library/datetime.html#datetime-objects) | :heavy_minus_sign:                                                           | End date of the rewards period                                               |
| `rate_per_day`                                                               | *float*                                                                      | :heavy_check_mark:                                                           | Daily reward rate                                                            |
| `total_rewards`                                                              | *Optional[float]*                                                            | :heavy_minus_sign:                                                           | Total rewards amount                                                         |