# Type

Type of notification:
- 1: Order cancellation
- 2: Order fill
- 3: Market registered
- 4: Market resolved
- 5: Reward payout
- 6: Child comment created


## Example Usage

```python
from polymarket_clob.models import Type

# Open enum: unrecognized values are captured as UnrecognizedInt
value: Type = 1
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `1`
- `2`
- `3`
- `4`
- `5`
- `6`
