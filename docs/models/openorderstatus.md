# OpenOrderStatus

Order status

## Example Usage

```python
from polymarket_clob.models import OpenOrderStatus

# Open enum: unrecognized values are captured as UnrecognizedStr
value: OpenOrderStatus = "ORDER_STATUS_LIVE"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"ORDER_STATUS_LIVE"`
- `"ORDER_STATUS_INVALID"`
- `"ORDER_STATUS_CANCELED_MARKET_RESOLVED"`
- `"ORDER_STATUS_CANCELED"`
- `"ORDER_STATUS_MATCHED"`
