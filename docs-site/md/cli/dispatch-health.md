# pso dispatch:health

> Ask the running services for their Dispatch health: whether each adapter reaches its broker, and the counters the runtime reports (dispatch:doctor checks the configuration and the broker from this machine)

Ask the running services for their Dispatch health: whether each adapter reaches its broker, and the counters the runtime reports (dispatch:doctor checks the configuration and the broker from this machine).

## Usage

```text
pso dispatch:health [--service <name>] [--json]
```

## Flags

`--service`, `--json`.

## Examples

```bash
pso dispatch:health
pso dispatch:health --service orders --json
```

## Verify the result

- It asks the running services; `pso dispatch:doctor` checks the configuration and the broker from this machine.

## Failure cases

- UNREACHABLE: the service is not running on its declared port.
- NOT-EXPOSED: a Spring service whose starter predates the `dispatch` health component (or that switched it off), or a Laravel service, whose web process holds no broker connection.

## Exit codes

`0` on success, `1` when the command ran and failed. See the [exit code table](cli/index.md#exit-codes).

## See also

- [operations/observability/health-and-observability](operations/observability/health-and-observability.md)
