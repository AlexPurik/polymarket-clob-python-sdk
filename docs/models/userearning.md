# UserEarning

User earnings for a specific market on a given day


## Fields

| Field                                                                | Type                                                                 | Required                                                             | Description                                                          |
| -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `date_`                                                              | [date](https://docs.python.org/3/library/datetime.html#date-objects) | :heavy_check_mark:                                                   | Date of the earnings                                                 |
| `condition_id`                                                       | *str*                                                                | :heavy_check_mark:                                                   | Condition ID of the market                                           |
| `asset_address`                                                      | *str*                                                                | :heavy_check_mark:                                                   | Address of the reward asset                                          |
| `maker_address`                                                      | *str*                                                                | :heavy_check_mark:                                                   | Address of the maker                                                 |
| `earnings`                                                           | *float*                                                              | :heavy_check_mark:                                                   | Amount of earnings in the asset                                      |
| `asset_rate`                                                         | *Optional[float]*                                                    | :heavy_minus_sign:                                                   | Exchange rate of the asset                                           |