# PaginatedUserRewardsMarkets

Paginated list of user rewards markets


## Fields

| Field                                                            | Type                                                             | Required                                                         | Description                                                      |
| ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- |
| `limit`                                                          | *int*                                                            | :heavy_check_mark:                                               | Maximum number of items per page                                 |
| `count`                                                          | *int*                                                            | :heavy_check_mark:                                               | Number of items in the current response                          |
| `total_count`                                                    | *Optional[int]*                                                  | :heavy_minus_sign:                                               | Total number of items across all pages                           |
| `next_cursor`                                                    | *str*                                                            | :heavy_check_mark:                                               | Cursor for the next page. "LTE=" indicates the last page.        |
| `data`                                                           | List[[models.UserRewardsMarket](../models/userrewardsmarket.md)] | :heavy_check_mark:                                               | N/A                                                              |