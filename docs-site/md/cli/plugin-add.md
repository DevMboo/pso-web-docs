# pso plugin:add

> Register a declarative plugin (a folder of the workspace or an npm package installed in it): validate its pso-plugin.json, refuse collisions with built-in commands, and pin its version and integrity hash in pso.workspace.json. Nothing of the plugin is executed and nothing is downloaded

Register a declarative plugin (a folder of the workspace or an npm package installed in it): validate its pso-plugin.json, refuse collisions with built-in commands, and pin its version and integrity hash in pso.workspace.json. Nothing of the plugin is executed and nothing is downloaded.

## Usage

```text
pso plugin:add <folder|package> [--dry-run] [--json]
```

## Flags

`--dry-run`, `--json`.

## Examples

```bash
pso plugin:add ./plugins/audit --dry-run
pso plugin:add ./plugins/audit
pso plugin:add pso-plugin-audit
```

## What it changes

- Reads the plugin's `pso-plugin.json`, hashes its files and adds `{ name, path, version, integrity }` to `plugins` in `pso.workspace.json`. Its generators (`pso make:<generator>`), rules (in `pso validate`) and commands (`pso <plugin>:<command>`) become available in this workspace.
- Nothing of the plugin is executed and nothing is downloaded: an npm plugin must already be installed in the workspace's node_modules.

## Illustrative output

This sample shows the shape of the result. Names, ports, digests and timings may differ in your workspace.

```text evidence="illustrative"
registered audit 1.0.0 (plugins/audit, sha256-505140ef7d66...)
  generator  make:audit-log               An audit log writer for one module
  rule       audit/no-console-log         warning: orchestrator code logs through the logger
```

## Verify the result

- `pso plugin:list` shows what the plugin contributes and that its integrity is verified.

## Failure cases

- Exit 1 with the manifest problems (`PSO_PLUGIN_MANIFEST_UNKNOWN_KEY`, `PSO_PLUGIN_MANIFEST_SCHEMA`, `PSO_PLUGIN_PATH`, ...) and nothing registered.
- `PSO_PLUGIN_COLLISION`: the plugin would contribute a built-in command, use a built-in family as its name, or reuse a name another plugin contributes.
- `PSO_PLUGIN_LINK`: the plugin contains a symbolic link or junction.
- `must be inside the workspace`: copy the plugin into the workspace or install it there with npm.
- `already registered`: use `pso plugin:update <name>`.

## Exit codes

`0` on success, `1` when the command ran and failed. See the [exit code table](cli/index.md#exit-codes).

## See also

- [reference/extending](reference/extending.md)
