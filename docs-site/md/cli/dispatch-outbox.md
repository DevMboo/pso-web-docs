# pso dispatch:outbox

> Enable the transactional outbox: in Spring Boot the pso_outbox Flyway migration and pso.dispatch.outbox.enabled; in Rust the pso_outbox migration and outbox in dispatch/pso.dispatch.json; the other native runtimes are checked (idempotent)

Enable the transactional outbox: in Spring Boot the pso_outbox Flyway migration and pso.dispatch.outbox.enabled; in Rust the pso_outbox migration and outbox in dispatch/pso.dispatch.json; the other native runtimes are checked (idempotent).

## Usage

```text
pso dispatch:outbox [--service <name>] [--dry-run] [--json]
```

## Flags

`--service`, `--dry-run`, `--json`.

## Examples

```bash
pso dispatch:outbox --service orders --dry-run
pso dispatch:outbox --service orders
```

## Failure cases

- Requires a Spring service with PostgreSQL and an installed Dispatch provider; the command does not implement a TypeScript outbox.

## Exit codes

`0` on success, `1` when the command ran and failed. See the [exit code table](cli/index.md#exit-codes).

## See also

- [dispatch/operate/outbox](dispatch/operate/outbox.md)
