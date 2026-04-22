# FeeDetails

Fee curve parameters for a market.


## Fields

| Field                             | Type                              | Required                          | Description                       | Example                           |
| --------------------------------- | --------------------------------- | --------------------------------- | --------------------------------- | --------------------------------- |
| `r`                               | *OptionalNullable[float]*         | :heavy_minus_sign:                | Fee rate                          | 0.02                              |
| `e`                               | *OptionalNullable[float]*         | :heavy_minus_sign:                | Fee curve exponent                | 2                                 |
| `to`                              | *OptionalNullable[bool]*          | :heavy_minus_sign:                | Whether fees apply to takers only | true                              |