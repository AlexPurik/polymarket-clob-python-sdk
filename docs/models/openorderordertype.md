# OpenOrderOrderType

Order type

## Example Usage

```python
from polymarket_clob.models import OpenOrderOrderType

# Open enum: unrecognized values are captured as UnrecognizedStr
value: OpenOrderOrderType = "GTC"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"GTC"`
- `"FOK"`
- `"GTD"`
- `"FAK"`
