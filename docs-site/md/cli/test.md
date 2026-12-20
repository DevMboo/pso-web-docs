# pso test

> Run the tests of every project (or the selected ones) with its native runner and report them in one PSO format. Default: unit tests only

Run the tests of every project (or the selected ones) with its native runner and report them in one PSO format. Default: unit tests only.

## Usage

```text
pso test [--service name] [--orchestrator name] [--fei name] [--mei name] [--all] [--type unit|contract|integration|e2e|all] [--filter pattern] [--failed] [--coverage] [--threshold-lines n] [--threshold-branches n] [--watch] [--timeout seconds] [--jobs n] [--toolchain auto|native|docker] [--report json|junit|html] [--out file] [--verbose] [--json] [--events]
```

## Flags

| Flag | What it does |
|---|---|
| `--service` | See the usage line and the task guide for this option. |
| `--orchestrator` | See the usage line and the task guide for this option. |
| `--fei` | See the usage line and the task guide for this option. |
| `--mei` | See the usage line and the task guide for this option. |
| `--all` | See the usage line and the task guide for this option. |
| `--type` | unit (default), contract, integration, e2e, all, or a comma list. |
| `--filter` | Only tests whose name contains this text. |
| `--failed` | Only the tests that failed in the last recorded run. |
| `--coverage` | Measure coverage with each project's own tool. |
| `--threshold-lines` | Fail (exit 1) when a project's line coverage is below this percentage. |
| `--threshold-branches` | The same for branches, where the tool measures them. |
| `--watch` | Re-run on change (Node projects only). |
| `--timeout` | Seconds before a runner is stopped (default 1800). |
| `--jobs` | Projects run in parallel (default: a quarter of the CPU cores, 1 to 4). |
| `--toolchain` | auto, native or docker. |
| `--report` | Also export the run: json, junit or html. |
| `--out` | Where --report writes. |
| `--verbose` | Stack traces and the runners' output. |
| `--json` | The canonical report on stdout. |
| `--events` | Progress as JSON lines (what Studio reads). |

## Examples

```bash
pso test
pso test --service catalog
pso test --all --type integration
pso test --failed
pso test --all --coverage --threshold-lines 80
pso test --orchestrator gateway --watch
pso test --all --report junit --out build/junit.xml
pso test --json
```

## What it changes

- Runs each selected project with its own runner (Maven Surefire, dotnet test, PHPUnit, pytest, node:test), natively or in the pinned toolchain image, and reads the runner's structured report.
- Records the run in `.infra/work/testing/runs/<run id>.json` (schema `pso.test-report/1`) and the runner's files in `<project>/.pso/test-results/<run id>/`.

## Illustrative output

This sample shows the shape of the result. Names, ports, digests and timings may differ in your workspace.

```text evidence="illustrative"
PASS  com.pso.catalog.application.rest.ProductControllerTests    8/8
TODO  com.pso.catalog.application.service.ProductServiceTests    0/5

Results:
  Total:        21
  Passed:       16
  Failed:        0
  Incomplete:    5

Status:   PASSED
```

## Verify the result

- Default: unit tests only; `--type` selects contract, integration, e2e or all.
- Pending scenarios are reported as incomplete, never as passed; a run with only pending tests ends `NOTHING FAILED, NOTHING PASSED`.

## Failure cases

- Exit codes: 1 test failures or coverage below a threshold, 2 usage, 3 runner or project failure (compilation, dependency, crash, timeout), 4 no test matched, 130 cancelled.
- `--watch` with a Java, .NET, PHP or Python project is refused with the runner's own alternative.

## Exit codes

`0` on success, `1` when the command ran and failed. See the [exit code table](cli/index.md#exit-codes).

## See also

- [testing/running](testing/running.md)
- [testing/diagnostics](testing/diagnostics.md)
