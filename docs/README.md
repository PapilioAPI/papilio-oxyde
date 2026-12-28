# Papilio Oxyde guide

Open named pools and use Oxyde models, transactions, native queries and migrations.

```python
from papilio_oxyde import execute_raw, open_pool

async def connect(url: str):
    async with open_pool(url) as pool:
        return await execute_raw("SELECT 1 AS alive", using=pool.name)
```

## Guides

- [Oxyde](oxyde.md)

## Optional dependencies

- `dishka` — `dishka>=1.8,<2`
