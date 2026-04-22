<!-- Start SDK Example Usage [usage] -->
```python
# Synchronous Example
import os
from polymarket_clob import PolymarketClob, models


with PolymarketClob(
    security=models.Security(
        poly_api_key=os.getenv("POLYMARKETCLOB_POLY_API_KEY", ""),
        poly_address=os.getenv("POLYMARKETCLOB_POLY_ADDRESS", ""),
        poly_signature=os.getenv("POLYMARKETCLOB_POLY_SIGNATURE", ""),
        poly_passphrase=os.getenv("POLYMARKETCLOB_POLY_PASSPHRASE", ""),
        poly_timestamp=os.getenv("POLYMARKETCLOB_POLY_TIMESTAMP", ""),
    ),
) as pc_client:

    res = pc_client.trade.post_order(order={
        "maker": "0x1234567890123456789012345678901234567890",
        "signer": "0x1234567890123456789012345678901234567890",
        "token_id": "0xabc123def456...",
        "maker_amount": "100000000",
        "taker_amount": "200000000",
        "side": "BUY",
        "expiration": "1735689600",
        "timestamp": "1735689600000",
        "metadata": "",
        "builder": "0x0000000000000000000000000000000000000000000000000000000000000000",
        "signature": "0x1234abcd...",
        "salt": 1234567890,
        "signature_type": 0,
    }, owner="f4f247b7-4ac7-ff29-a152-04fda0a8755a", order_type="GTC", defer_exec=False)

    # Handle response
    print(res)
```

</br>

The same SDK client can also be used to make asynchronous requests by importing asyncio.

```python
# Asynchronous Example
import asyncio
import os
from polymarket_clob import PolymarketClob, models

async def main():

    async with PolymarketClob(
        security=models.Security(
            poly_api_key=os.getenv("POLYMARKETCLOB_POLY_API_KEY", ""),
            poly_address=os.getenv("POLYMARKETCLOB_POLY_ADDRESS", ""),
            poly_signature=os.getenv("POLYMARKETCLOB_POLY_SIGNATURE", ""),
            poly_passphrase=os.getenv("POLYMARKETCLOB_POLY_PASSPHRASE", ""),
            poly_timestamp=os.getenv("POLYMARKETCLOB_POLY_TIMESTAMP", ""),
        ),
    ) as pc_client:

        res = await pc_client.trade.post_order_async(order={
            "maker": "0x1234567890123456789012345678901234567890",
            "signer": "0x1234567890123456789012345678901234567890",
            "token_id": "0xabc123def456...",
            "maker_amount": "100000000",
            "taker_amount": "200000000",
            "side": "BUY",
            "expiration": "1735689600",
            "timestamp": "1735689600000",
            "metadata": "",
            "builder": "0x0000000000000000000000000000000000000000000000000000000000000000",
            "signature": "0x1234abcd...",
            "salt": 1234567890,
            "signature_type": 0,
        }, owner="f4f247b7-4ac7-ff29-a152-04fda0a8755a", order_type="GTC", defer_exec=False)

        # Handle response
        print(res)

asyncio.run(main())
```
<!-- End SDK Example Usage [usage] -->