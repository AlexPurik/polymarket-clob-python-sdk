# BuilderAPIKeyResponse

Response containing a newly created builder API key


## Fields

| Field                                             | Type                                              | Required                                          | Description                                       |
| ------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------- |
| `key`                                             | *str*                                             | :heavy_check_mark:                                | Unique UUID identifier for the builder API key    |
| `secret`                                          | *str*                                             | :heavy_check_mark:                                | Base64-encoded secret key for HMAC authentication |
| `passphrase`                                      | *str*                                             | :heavy_check_mark:                                | Hex-encoded passphrase for secret decryption      |