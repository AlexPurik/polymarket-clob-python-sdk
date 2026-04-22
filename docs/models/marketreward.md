# MarketReward

Market with raw reward configurations


## Fields

| Field                                                    | Type                                                     | Required                                                 | Description                                              |
| -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- |
| `condition_id`                                           | *str*                                                    | :heavy_check_mark:                                       | Condition ID of the market                               |
| `question`                                               | *str*                                                    | :heavy_check_mark:                                       | Market question                                          |
| `market_slug`                                            | *Optional[str]*                                          | :heavy_minus_sign:                                       | URL slug for the market                                  |
| `event_slug`                                             | *Optional[str]*                                          | :heavy_minus_sign:                                       | URL slug for the event                                   |
| `image`                                                  | *Optional[str]*                                          | :heavy_minus_sign:                                       | URL to market image                                      |
| `rewards_max_spread`                                     | *Optional[float]*                                        | :heavy_minus_sign:                                       | Maximum spread for rewards eligibility                   |
| `rewards_min_size`                                       | *Optional[float]*                                        | :heavy_minus_sign:                                       | Minimum order size for rewards eligibility               |
| `market_competitiveness`                                 | *Optional[float]*                                        | :heavy_minus_sign:                                       | Competitiveness score of the market                      |
| `tokens`                                                 | List[[models.RewardsToken](../models/rewardstoken.md)]   | :heavy_check_mark:                                       | N/A                                                      |
| `rewards_config`                                         | List[[models.RewardsConfig](../models/rewardsconfig.md)] | :heavy_minus_sign:                                       | N/A                                                      |