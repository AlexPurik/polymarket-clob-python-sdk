# APIKeyResponse


## Fields

| Field                                             | Type                                              | Required                                          | Description                                       | Example                                           |
| ------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------- |
| `api_key`                                         | *str*                                             | :heavy_check_mark:                                | UUID of the API key                               | f4f247b7-4ac7-ff29-a152-04fda0a8755a              |
| `secret`                                          | *str*                                             | :heavy_check_mark:                                | Base64-encoded secret key for HMAC authentication |                                                   |
| `passphrase`                                      | *str*                                             | :heavy_check_mark:                                | Hex-encoded passphrase for secret decryption      |                                                   |