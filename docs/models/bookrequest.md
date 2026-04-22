# BookRequest


## Fields

| Field                                                            | Type                                                             | Required                                                         | Description                                                      | Example                                                          |
| ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- |
| `token_id`                                                       | *str*                                                            | :heavy_check_mark:                                               | Token ID (asset ID)                                              | 0xabc123def456...                                                |
| `side`                                                           | [Optional[models.BookRequestSide]](../models/bookrequestside.md) | :heavy_minus_sign:                                               | Order side (optional, not used for midpoint calculation)         | BUY                                                              |