# pso make:migration

> Create the next database migration of a PostgreSQL-backed service, with its runtime's own tool: Flyway (V<n>__<name>.sql) for Spring Boot, a Laravel migration, `dotnet ef migrations add`, an Alembic revision or `manage.py makemigrations`

Create the next database migration of a PostgreSQL-backed service, with its runtime's own tool: Flyway (V<n>__<name>.sql) for Spring Boot, a Laravel migration, `dotnet ef migrations add`, an Alembic revision or `manage.py makemigrations`.

## Usage

```text
pso make:migration <name> --service <name> [--toolchain auto|native|docker] [--dry-run] [--json]
```

## Flags

`--service`, `--toolchain`, `--dry-run`, `--json`.

## Examples

```bash
pso make:migration add-orders --service orders
```

## Failure cases

- `has no database`: create the service with `--db postgres`.

## Exit codes

`0` on success, `1` when the command ran and failed. See the [exit code table](cli/index.md#exit-codes).

## See also

- [backends/spring/persistence](backends/spring/persistence.md)
