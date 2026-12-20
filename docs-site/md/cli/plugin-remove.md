# pso plugin:remove

> Unregister a plugin: its generators, rules and commands stop being available. The plugin's files are left in place

Unregister a plugin: its generators, rules and commands stop being available. The plugin's files are left in place.

## Usage

```text
pso plugin:remove <name> [--dry-run] [--json]
```

## Flags

`--dry-run`, `--json`.

## Examples

```bash
pso plugin:remove audit --dry-run
pso plugin:remove audit
```

## What it changes

- Removes the entry from `plugins` in `pso.workspace.json`; the plugin's generators, rules and commands stop being available. The plugin's files are not deleted.

## Failure cases

- `is not registered`: see `pso plugin:list`.

## Exit codes

`0` on success, `1` when the command ran and failed. See the [exit code table](cli/index.md#exit-codes).

## See also

- [reference/extending](reference/extending.md)
