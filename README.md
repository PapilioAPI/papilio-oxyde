<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="540" alt="Papilio Oxyde">
  </picture>
  <h1>Papilio Oxyde</h1>
  <p dir="ltr">
    <a href="https://github.com/PapilioAPI/papilio-oxyde/blob/main/CHANGELOG.md"><img alt="Repository version 0.1.0" src="https://img.shields.io/badge/version-0.1.0-2458B8"></a>
    <a href="https://pypi.org/project/papilio-oxyde/"><img alt="PyPI" src="https://img.shields.io/pypi/v/papilio-oxyde?color=2458B8"></a>
    <a href="https://t.me/papilio_framework"><img alt="Papilio Telegram channel" src="https://img.shields.io/badge/Telegram-Papilio-26A5E4?logo=telegram&amp;logoColor=white"></a>
    <a href="https://pypi.org/project/papilio-oxyde/"><img alt="Python 3.13+" src="https://img.shields.io/badge/Python-3.13%2B-3776AB?logo=python&amp;logoColor=white"></a>
    <a href="https://github.com/PapilioAPI/papilio-oxyde/blob/main/LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-7C3AED"></a>
  </p>
  <p>
    <a href="https://github.com/PapilioAPI/papilio-oxyde/tree/main/docs">Documentation</a> ·
    <a href="https://github.com/PapilioAPI/papilio-oxyde/releases">Releases</a> ·
    <a href="https://github.com/PapilioAPI/papilio-oxyde/blob/main/CHANGELOG.md">Changelog</a> ·
    <a href="https://github.com/PapilioAPI/papilio-oxyde/blob/main/CONTRIBUTING.md">Contributing</a> ·
    <a href="https://github.com/PapilioAPI/papilio-oxyde/issues">Issues</a> ·
    <a href="https://github.com/PapilioAPI/papilio-oxyde/blob/main/README.fa.md">فارسی</a>
  </p>
</div>

Open named pools and use Oxyde models, transactions, native queries and migrations.

Keep the pool open for the application lifetime. Start transactions around related writes and run migrations separately.

## Installation

```sh
python -m pip install papilio-oxyde
```

## Quickstart

Save this as orders.py. It creates a temporary SQLite schema and prints ['A'] after reading the unpaid orders in one transaction.

```python
from asyncio import run

from papilio_oxyde import open_pool, transactions
from papilio_oxyde.orm import Field, Model, create_tables


class Order(Model):
    id: int | None = Field(default=None, db_pk=True)
    number: str = Field(db_unique=True, max_length=32)
    paid: bool = False

    class Meta:
        is_table = True
        table_name = "orders"


async def main() -> None:
    async with open_pool("sqlite::memory:", name="orders") as pool:
        await create_tables(pool)
        async with transactions.atomic(using=pool.name):
            await Order.objects.create(number="A", using=pool.name)
            stmt = Order.objects.filter(paid=False)
            orders = await stmt.all(using=pool.name)
            print([order.number for order in orders])


if __name__ == "__main__":
    run(main())
```

## Optional features

`dishka`

```sh
python -m pip install "papilio-oxyde[dishka]"
```

## Guides

- [Oxyde](https://github.com/PapilioAPI/papilio-oxyde/blob/main/docs/oxyde.md)

## Related packages

[`papilio-sql`](https://github.com/PapilioAPI/papilio-sql) · [`papilio-sqlalchemy`](https://github.com/PapilioAPI/papilio-sqlalchemy) · [`papilio-tortoise`](https://github.com/PapilioAPI/papilio-tortoise) · [All Papilio packages](https://github.com/PapilioAPI/papilio#explore-the-ecosystem)

## License

This project is distributed under the [MIT License](https://github.com/PapilioAPI/papilio-oxyde/blob/main/LICENSE).

---

[Architecture](https://github.com/PapilioAPI/papilio-oxyde/blob/main/ARCHITECTURE.md) · [Contributing](https://github.com/PapilioAPI/papilio-oxyde/blob/main/CONTRIBUTING.md) · [Security](https://github.com/PapilioAPI/papilio-oxyde/blob/main/SECURITY.md)
