<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="1120" alt="Papilio Oxyde">
  </picture>
  <h1>Papilio Oxyde</h1>
</div>

[English](README.md) · [راهنما](docs/README.md) · [معماری](ARCHITECTURE.md) · [مشارکت](CONTRIBUTING.md) · [امنیت](SECURITY.md) · [MIT](LICENSE)

مدیریت اتصال‌ها، مدل‌ها، کوئری‌های بومی، تراکنش و مهاجرت در Oxyde.

استخر اتصال را در طول عمر برنامه باز نگه دارید. نوشتن‌های وابسته را در یک تراکنش و مهاجرت را جداگانه اجرا کنید.

## نصب از کد محلی

پایتون >=3.13 · دستور را از ریشهٔ مخزن در یک محیط مجازی اجرا کنید.

```sh
python -m pip install "papilio-helpers @ git+https://github.com/PapilioAPI/papilio-helpers.git@main" "papilio-sql @ git+https://github.com/PapilioAPI/papilio-sql.git@main" .
```

وابستگی‌های خانواده از شاخهٔ اصلی دریافت می‌شوند. برای نصب تکرارپذیر، شناسهٔ کامیت را جایگزین `main` کنید.

## نمونه

```python
from papilio_oxyde import execute_raw, open_pool

async def connect(url: str):
    async with open_pool(url) as pool:
        return await execute_raw("SELECT 1 AS alive", using=pool.name)
```

## امکانات اختیاری

`dishka`

نمونهٔ نصب

```sh
python -m pip install "papilio-helpers @ git+https://github.com/PapilioAPI/papilio-helpers.git@main" "papilio-sql @ git+https://github.com/PapilioAPI/papilio-sql.git@main" ".[dishka]"
```

## بسته‌های مرتبط

[`papilio-sql`](https://github.com/PapilioAPI/papilio-sql) · [`papilio-sqlalchemy`](https://github.com/PapilioAPI/papilio-sqlalchemy) · [`papilio-tortoise`](https://github.com/PapilioAPI/papilio-tortoise) · [همهٔ بسته‌های Papilio](https://github.com/PapilioAPI/papilio/blob/main/README.fa.md#ابزارهای-اکوسیستم)

[راهنمای استفاده و تنظیمات](docs/README.md) · [GitHub Issues](https://github.com/PapilioAPI/papilio-oxyde/issues)
