# pso security:audit

> Audit dependencies: npm audit for Node projects; for Maven projects a SNAPSHOT/version-range scan and a CVE scan with OSV-Scanner when it is installed (exit 1 on findings; --strict also when a scan could not run)

Audit dependencies: npm audit for Node projects; for Maven projects a SNAPSHOT/version-range scan and a CVE scan with OSV-Scanner when it is installed (exit 1 on findings; --strict also when a scan could not run).

## Usage

```text
pso security:audit [--strict] [--json]
```

## Flags

| Flag | What it does |
|---|---|
| `--strict` | Also fail (exit 1) when a scan could not run (`skipped`, `unavailable`). |
| `--json` | See the usage line and the task guide for this option. |

## Examples

```bash
pso security:audit
pso security:audit --strict --json
```

## What it changes

- Node services: `npm audit` (needs a lockfile and the network). Maven services: a SNAPSHOT/version-range scan of the POM, and a CVE scan of the dependencies with OSV-Scanner when it is installed (it asks osv.dev; `PSO_OSV_SCANNER` names another executable).

## Failure cases

- A scan that cannot run (OSV-Scanner not installed, osv.dev unreachable, no lockfile) is reported as `unavailable` or `skipped` with the reason: its dependencies were NOT checked, and it is never shown as `ok`.

## Exit codes

`0` on success, `1` when the command ran and failed. See the [exit code table](cli/index.md#exit-codes).

## See also

- [security/protection/auditing](security/protection/auditing.md)
