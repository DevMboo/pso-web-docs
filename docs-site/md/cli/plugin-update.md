# pso plugin:update

> Accept the current files of a registered plugin after reviewing them: validate it again and record its new version and integrity hash

Accept the current files of a registered plugin after reviewing them: validate it again and record its new version and integrity hash.

## Usage

```text
pso plugin:update <name> [--dry-run] [--json]
```

## Flags

`--dry-run`, `--json`.

## Examples

```bash
pso plugin:update audit --dry-run
pso plugin:update audit
```

## What it changes

- Validates the plugin again and records its current version and integrity hash: the explicit acceptance of a changed plugin. Run it after reviewing the change.

## Illustrative output

This sample shows the shape of the result. Names, ports, digests and timings may differ in your workspace.

```text evidence="illustrative"
updated audit: 1.0.0 -> 1.0.0 (sha256-505140ef7d66... -> sha256-9479e85b4a74...)
```

## Failure cases

- `is not registered`: see `pso plugin:list`.
- Exit 1 with the manifest or collision problems of the new files; the old registration is kept.

## Exit codes

`0` on success, `1` when the command ran and failed. See the [exit code table](cli/index.md#exit-codes).

## See also

- [reference/extending](reference/extending.md)
