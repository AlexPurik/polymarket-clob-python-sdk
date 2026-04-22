# MakerOrder


## Fields

| Field                                                          | Type                                                           | Required                                                       | Description                                                    |
| -------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- |
| `order_id`                                                     | *Optional[str]*                                                | :heavy_minus_sign:                                             | Order ID (hash)                                                |
| `owner`                                                        | *Optional[str]*                                                | :heavy_minus_sign:                                             | Owner UUID                                                     |
| `maker_address`                                                | *Optional[str]*                                                | :heavy_minus_sign:                                             | Maker address                                                  |
| `matched_amount`                                               | *Optional[str]*                                                | :heavy_minus_sign:                                             | Matched amount                                                 |
| `price`                                                        | *Optional[str]*                                                | :heavy_minus_sign:                                             | Price                                                          |
| `fee_rate_bps`                                                 | *Optional[str]*                                                | :heavy_minus_sign:                                             | Fee rate in basis points                                       |
| `asset_id`                                                     | *Optional[str]*                                                | :heavy_minus_sign:                                             | Asset ID                                                       |
| `outcome`                                                      | *Optional[str]*                                                | :heavy_minus_sign:                                             | Outcome                                                        |
| `side`                                                         | [Optional[models.MakerOrderSide]](../models/makerorderside.md) | :heavy_minus_sign:                                             | N/A                                                            |