<div align="center" dir="rtl">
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
    <a href="https://github.com/PapilioAPI/papilio-oxyde/tree/main/docs">مستندات</a> ·
    <a href="https://github.com/PapilioAPI/papilio-oxyde/releases">انتشارها</a> ·
    <a href="https://github.com/PapilioAPI/papilio-oxyde/blob/main/CHANGELOG.md">تغییرات</a> ·
    <a href="https://github.com/PapilioAPI/papilio-oxyde/blob/main/CONTRIBUTING.md">مشارکت</a> ·
    <a href="https://github.com/PapilioAPI/papilio-oxyde/issues">گزارش مشکل</a> ·
    <a href="https://github.com/PapilioAPI/papilio-oxyde/blob/main/README.md">English</a>
  </p>
</div>

<div dir="rtl">

مدیریت اتصال‌ها، مدل‌ها، کوئری‌های بومی، تراکنش و مهاجرت در Oxyde.

استخر اتصال را در طول عمر برنامه باز نگه دارید. نوشتن‌های وابسته را در یک تراکنش و مهاجرت را جداگانه اجرا کنید.

## نصب

<div dir="ltr">

```sh
python -m pip install papilio-oxyde
```

</div>

## نمونهٔ استفاده

کد را در orders.py ذخیره کنید. مثال با SQLite در حافظه، سفارش را در یک تراکنش ثبت می‌کند و شمارهٔ سفارش پرداخت‌نشده یعنی A را نمایش می‌دهد.

<div dir="ltr">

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

</div>

## امکانات اختیاری

`dishka`

<div dir="ltr">

```sh
python -m pip install "papilio-oxyde[dishka]"
```

</div>

## راهنماهای کاربردی

- [Oxyde](https://github.com/PapilioAPI/papilio-oxyde/blob/main/docs/oxyde.md)

## بسته‌های مرتبط

[`papilio-sql`](https://github.com/PapilioAPI/papilio-sql) · [`papilio-sqlalchemy`](https://github.com/PapilioAPI/papilio-sqlalchemy) · [`papilio-tortoise`](https://github.com/PapilioAPI/papilio-tortoise) · [همهٔ بسته‌های Papilio](https://github.com/PapilioAPI/papilio/blob/main/README.fa.md#ابزارهای-اکوسیستم)

## مجوز

کد این پروژه با [مجوز MIT](https://github.com/PapilioAPI/papilio-oxyde/blob/main/LICENSE) منتشر می‌شود.

---

[معماری](https://github.com/PapilioAPI/papilio-oxyde/blob/main/ARCHITECTURE.md) · [مشارکت](https://github.com/PapilioAPI/papilio-oxyde/blob/main/CONTRIBUTING.md) · [امنیت](https://github.com/PapilioAPI/papilio-oxyde/blob/main/SECURITY.md)

</div>
