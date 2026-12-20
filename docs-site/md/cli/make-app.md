# pso make:app

> Generate a app in the current (or --service) project

Generate a app in the current (or --service) project.

## Usage

```text
pso make:app <name> [--service <name>] [--app <django-app>] [--dry-run] [--force] [--json]
```

## Flags

`--service`, `--app`, `--dry-run`, `--force`, `--json`.

## Examples

```bash
pso make:app orders --service reports
```

## What it changes

- Django services only: creates a Django application (apps.py, models, views, serializers, urls, migrations package) inside the service and adds it to INSTALLED_APPS.

## Failure cases

- `only for Django services`: the other runtimes have no application unit; use make:controller, make:entity or make:service.

## Exit codes

`0` on success, `1` when the command ran and failed. See the [exit code table](cli/index.md#exit-codes).

## See also

- [backends/spring/persistence](backends/spring/persistence.md)
