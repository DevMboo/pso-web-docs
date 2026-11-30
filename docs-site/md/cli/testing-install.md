# pso testing:install

> Add PSO Testing to existing projects (library, coverage tool, test directory, runner script), idempotent; existing tests and compatible settings are kept

Add PSO Testing to existing projects (library, coverage tool, test directory, runner script), idempotent; existing tests and compatible settings are kept.

## Usage

```text
pso testing:install [--service name] [--orchestrator name] [--fei name] [--mei name] [--all] [--dry-run] [--no-install] [--json]
```

## Flags

`--service`, `--orchestrator`, `--fei`, `--mei`, `--all`, `--dry-run`, `--no-install`, `--json`.

## Examples

```bash
pso testing:install --all --dry-run
pso testing:install --all
pso testing:install --service billing
```

## What it changes

- Adds the PSO testing library of each project's ecosystem and its coverage tool as development dependencies, vendors PSO packages the way the project receives them and refreshes the lock files.
- Never writes or rewrites a test file; existing packages, scripts and other test runners are kept.

## Verify the result

- Running it again changes nothing.
- An incompatible project (React older than 18, JUnit 4 only, xunit 2, PHPUnit older than 12, no pytest dev group) is refused before anything is written.

## Failure cases

- A lock that cannot be refreshed (offline, a private registry) stops the project with the tool's message; nothing else is changed for it.

## Exit codes

`0` on success, `1` when the command ran and failed. See the [exit code table](cli/index.md#exit-codes).

## See also

- [testing/installation](testing/installation.md)
