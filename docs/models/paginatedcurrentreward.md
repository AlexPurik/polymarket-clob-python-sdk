# PaginatedCurrentReward

Paginated list of current reward configurations


## Fields

| Field                                                     | Type                                                      | Required                                                  | Description                                               |
| --------------------------------------------------------- | --------------------------------------------------------- | --------------------------------------------------------- | --------------------------------------------------------- |
| `limit`                                                   | *int*                                                     | :heavy_check_mark:                                        | Maximum number of items per page                          |
| `count`                                                   | *int*                                                     | :heavy_check_mark:                                        | Number of items in the current response                   |
| `next_cursor`                                             | *str*                                                     | :heavy_check_mark:                                        | Cursor for the next page. "LTE=" indicates the last page. |
| `data`                                                    | List[[models.CurrentReward](../models/currentreward.md)]  | :heavy_check_mark:                                        | N/A                                                       |