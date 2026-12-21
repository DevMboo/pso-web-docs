# pso frontend:prune

> Remove old published releases from site roots: keeps the newest N (--retain, default 5), and always the active release and the one it replaced. Without a project: every FEI and MEI of the workspace in the environment's sites

Remove old published releases from site roots: keeps the newest N (--retain, default 5), and always the active release and the one it replaced. Without a project: every FEI and MEI of the workspace in the environment's sites.

## Usage

```text
pso frontend:prune [<project>] --env <name> | --site <dir> [--retain 5] [--json]
```

## Flags

`--env`, `--site`, `--retain`, `--json`.

## Examples

```bash
pso frontend:prune --env local
pso frontend:prune customers --env local --retain 3
pso frontend:prune --site ./site --retain 5
```

## What it changes

- Removes old releases from site roots: each keeps the newest N (`--retain`, default 5), and always the active release and the one it replaced. Without a project, every FEI and MEI of the workspace.

## Failure cases

- `--retain` must be a number from 2 to 100.
- A MEI not hosted by any FEI of the environment is skipped and reported.

## Exit codes

`0` on success, `1` when the command ran and failed. See the [exit code table](cli/index.md#exit-codes).

## See also

- [frontend/ship/releases](frontend/ship/releases.md)
