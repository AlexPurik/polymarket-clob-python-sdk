# SendOrderResponseStatus

Status of the order after processing

## Example Usage

```python
from polymarket_clob.models import SendOrderResponseStatus

# Open enum: unrecognized values are captured as UnrecognizedStr
value: SendOrderResponseStatus = "live"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"live"`
- `"matched"`
- `"delayed"`
