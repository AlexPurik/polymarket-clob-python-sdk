# PaginatedMultiMarketInfo

Paginated list of markets with rewards and trading metrics


## Fields

| Field                                                        | Type                                                         | Required                                                     | Description                                                  |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `limit`                                                      | *int*                                                        | :heavy_check_mark:                                           | Maximum number of items per page                             |
| `count`                                                      | *int*                                                        | :heavy_check_mark:                                           | Number of items in the current response                      |
| `next_cursor`                                                | *str*                                                        | :heavy_check_mark:                                           | Cursor for the next page. "LTE=" indicates the last page.    |
| `data`                                                       | List[[models.MultiMarketInfo](../models/multimarketinfo.md)] | :heavy_check_mark:                                           | N/A                                                          |