# pso test:report

> Show or export a recorded test run (default: the newest)

Show or export a recorded test run (default: the newest).

## Usage

```text
pso test:report [run-id] [--report json|junit|html] [--out file] [--json]
```

## Flags

`--report`, `--out`, `--json`.

## Examples

```bash
pso test:report
pso test:report --report html
pso test:report 20261129134515-ecdc0e1f --report junit --out build/junit.xml
```

## What it changes

- Prints a recorded run (default: the newest) or exports it as JSON, JUnit XML or a self-contained HTML page that runs no script.

## Failure cases

- `No recorded test run`: run `pso test` first.

## Exit codes

`0` on success, `1` when the command ran and failed. See the [exit code table](cli/index.md#exit-codes).

## See also

- [testing/running](testing/running.md)
