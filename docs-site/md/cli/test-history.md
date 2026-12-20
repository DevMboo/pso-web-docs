# pso test:history

> List the recorded test runs of this workspace (.infra/work/testing), or delete them

List the recorded test runs of this workspace (.infra/work/testing), or delete them.

## Usage

```text
pso test:history [--clear] [--yes] [--json]
```

## Flags

`--clear`, `--yes`, `--json`.

## Examples

```bash
pso test:history
pso test:history --json
pso test:history --clear --yes
```

## What it changes

- Lists the recorded runs of the workspace (the last 50; `PSO_TEST_HISTORY` changes it).

## Failure cases

- `--clear` without `--yes` deletes nothing.

## Exit codes

`0` on success, `1` when the command ran and failed. See the [exit code table](cli/index.md#exit-codes).

## See also

- [testing/running](testing/running.md)
