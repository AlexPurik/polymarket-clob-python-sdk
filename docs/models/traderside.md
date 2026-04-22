# TraderSide

Trader side (TAKER or MAKER)

## Example Usage

```python
from polymarket_clob.models import TraderSide

# Open enum: unrecognized values are captured as UnrecognizedStr
value: TraderSide = "TAKER"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"TAKER"`
- `"MAKER"`
