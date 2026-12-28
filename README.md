<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="540" alt="Papilio Oxyde">
  </picture>
  <h1>Papilio Oxyde</h1>
</div>

[فارسی](README.fa.md) · [Guides](docs/README.md) · [Architecture](ARCHITECTURE.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [MIT](LICENSE)

Open named pools and use Oxyde models, transactions, native queries and migrations.

Keep the pool open for the application lifetime. Start transactions around related writes and run migrations separately.

## Install from source

Development build • Python >=3.13. Run in a virtual environment from the repository root.

```sh
python -m pip install "papilio-helpers @ git+https://github.com/PapilioAPI/papilio-helpers.git@main" "papilio-sql @ git+https://github.com/PapilioAPI/papilio-sql.git@main" .
```

Git installs the related packages from their main branches. Pin each reference to a commit for reproducible builds.

## Example

```python
from papilio_oxyde import execute_raw, open_pool

async def connect(url: str):
    async with open_pool(url) as pool:
        return await execute_raw("SELECT 1 AS alive", using=pool.name)
```

## Optional features

`dishka`

Example installation

```sh
python -m pip install "papilio-helpers @ git+https://github.com/PapilioAPI/papilio-helpers.git@main" "papilio-sql @ git+https://github.com/PapilioAPI/papilio-sql.git@main" ".[dishka]"
```

[Usage and configuration](docs/README.md) · [GitHub Issues](https://github.com/PapilioAPI/papilio-oxyde/issues)
