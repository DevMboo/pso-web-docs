# pso plugin:list

> List the registered plugins, what each contributes, and whether its files still match the pinned integrity (exit 1 when a plugin has a problem)

List the registered plugins, what each contributes, and whether its files still match the pinned integrity (exit 1 when a plugin has a problem).

## Usage

```text
pso plugin:list [--json]
```

## Flags

`--json`.

## Examples

```bash
pso plugin:list
pso plugin:list --json
```

## What it changes

- Read-only: examines every registered plugin (manifest, files, integrity, collisions) without running any of it.

## Illustrative output

This sample shows the shape of the result. Names, ports, digests and timings may differ in your workspace.

```text evidence="illustrative"
audit                    1.0.0      ok      plugins/audit
  generator  make:audit-log               An audit log writer for one module
```

## Failure cases

- Exit 1 when a plugin has a problem: `PSO_PLUGIN_INTEGRITY` (its files changed since registration: review, then `pso plugin:update`), `PSO_PLUGIN_MISSING` (the folder is gone, or the npm package is not installed), a manifest problem or a collision.

## Exit codes

`0` on success, `1` when the command ran and failed. See the [exit code table](cli/index.md#exit-codes).

## See also

- [reference/extending](reference/extending.md)
