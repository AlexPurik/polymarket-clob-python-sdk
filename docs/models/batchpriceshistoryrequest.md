# BatchPricesHistoryRequest


## Fields

| Field                                                           | Type                                                            | Required                                                        | Description                                                     |
| --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- |
| `markets`                                                       | List[*str*]                                                     | :heavy_check_mark:                                              | List of market asset ids to query. Maximum 20.                  |
| `start_ts`                                                      | *Optional[float]*                                               | :heavy_minus_sign:                                              | Filter by items after this unix timestamp (seconds).            |
| `end_ts`                                                        | *Optional[float]*                                               | :heavy_minus_sign:                                              | Filter by items before this unix timestamp (seconds).           |
| `interval`                                                      | [Optional[models.Interval]](../models/interval.md)              | :heavy_minus_sign:                                              | Time interval for data aggregation.                             |
| `fidelity`                                                      | *Optional[int]*                                                 | :heavy_minus_sign:                                              | Accuracy of the data expressed in minutes. Default is 1 minute. |