# MarketByTokenResponse

Response for GET /markets-by-token/{token_id} — condition ID and both token IDs in the market.


## Fields

| Field                                                                         | Type                                                                          | Required                                                                      | Description                                                                   | Example                                                                       |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `condition_id`                                                                | *str*                                                                         | :heavy_check_mark:                                                            | The condition ID of the market containing the given token                     | 0xbd31dc8a20211944f6b70f31557f1001557b59905b7738480ca09bd4532f84af            |
| `primary_token_id`                                                            | *str*                                                                         | :heavy_check_mark:                                                            | The primary (Yes) token ID                                                    | 71321045679252212594626385532706912750332728571942532289631379312455583992563 |
| `secondary_token_id`                                                          | *str*                                                                         | :heavy_check_mark:                                                            | The secondary (No) token ID                                                   | 52114319501245915516055106046884209969926127482827954674443846427813813222426 |