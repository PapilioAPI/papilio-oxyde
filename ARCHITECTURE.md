# Papilio Oxyde architecture

Open named pools and use Oxyde models, transactions, native queries and migrations.

## Usage boundary

Keep the pool open for the application lifetime. Start transactions around related writes and run migrations separately.

## Package boundary

The repository builds `papilio_oxyde` from the directory of the same name at the repository root. Start at [the public API](papilio_oxyde/__init__.py).

The package groups its public code under `dishka`, `migrations`, `orm`, `pool`, `transactions`.

## Family dependencies

```mermaid
graph LR
    papilio-oxyde --> papilio-sql

```

## Import migration

This project owns the `oxyde` functionality extracted from `papilio-db`. Import it through `papilio_oxyde`. [See usage](docs/README.md).
