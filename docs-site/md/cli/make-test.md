# pso make:test

> Write a test of an existing component (or, with --type contract, of a declared Dispatch event) in the project's native test framework; unknown scenarios are generated as pending

Write a test of an existing component (or, with --type contract, of a declared Dispatch event) in the project's native test framework; unknown scenarios are generated as pending.

## Usage

```text
pso make:test <Component|event.name> [--service name] [--orchestrator name] [--fei name] [--mei name] [--type unit|integration|contract|e2e] [--dry-run] [--force] [--json]
```

## Flags

`--service`, `--orchestrator`, `--fei`, `--mei`, `--type`, `--dry-run`, `--force`, `--json`.

## Examples

```bash
pso make:test ProductService --service catalog
pso make:test ProductService --service catalog --type integration
pso make:test DetailPage --mei mei-catalog
pso make:test stock.reserved --service intel --type contract
pso make:test ProductService --orchestrator gateway --dry-run
```

## What it changes

- Writes a native test of an existing component in the project's test folder, with Arrange/Act/Assert and one pending scenario per public method.
- With `--type contract` and an event name: a test that checks the event is declared with a schema (Spring Boot, FastAPI, Django).

## Illustrative output

This sample shows the shape of the result. Names, ports, digests and timings may differ in your workspace.

```text evidence="illustrative"
created    src/test/java/com/pso/catalog/application/service/ProductServiceTests.java
```

## Failure cases

- `No component named` or `is ambiguous`: the message lists what was searched or found.
- An existing file is never replaced without `--force`.

## Exit codes

`0` on success, `1` when the command ran and failed. See the [exit code table](cli/index.md#exit-codes).

## See also

- [testing/generators](testing/generators.md)
