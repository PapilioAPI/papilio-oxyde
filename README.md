<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="540" alt="Papilio Oxyde">
  </picture>
  <h1>Papilio Oxyde</h1>
  <p>Connection pools, models, transactions and migrations for Oxyde.</p>

[فارسی](README.fa.md) · [Verification plan](tests/README.md) · [MIT](LICENSE)

</div>

## Development status

This private scaffold provides an importable package for Python 3.13+.
The feature API is still in design.

[Existing implementation](https://github.com/PapilioAPI/papilio-db/tree/main/papilio_db/oxyde)

## Local installation

Run these commands from the repository root in a virtual environment.

```sh
python -m pip install .
python -c "import papilio_oxyde"
```

A successful import exits silently.
