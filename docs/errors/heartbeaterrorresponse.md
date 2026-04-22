# HeartbeatErrorResponse

Error response when heartbeat ID doesn't match


## Fields

| Field                                                | Type                                                 | Required                                             | Description                                          | Example                                              |
| ---------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------- |
| `error`                                              | *str*                                                | :heavy_check_mark:                                   | Error message                                        | Invalid Heartbeat ID                                 |
| `heartbeat_id`                                       | *str*                                                | :heavy_check_mark:                                   | The expected heartbeat ID that should have been used | 550e8400-e29b-41d4-a716-446655440000                 |