# TradeStatus

Trade status

## Example Usage

```python
from polymarket_clob.models import TradeStatus

# Open enum: unrecognized values are captured as UnrecognizedStr
value: TradeStatus = "TRADE_STATUS_CONFIRMED"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"TRADE_STATUS_CONFIRMED"`
- `"TRADE_STATUS_FAILED"`
- `"TRADE_STATUS_RETRYING"`
- `"TRADE_STATUS_MATCHED"`
- `"TRADE_STATUS_MINED"`
