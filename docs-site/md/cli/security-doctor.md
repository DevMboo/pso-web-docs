# pso security:doctor

> Diagnose the security setup: the static checks, then the key source answers (JWKS fetched as the runtime fetches it), the clock agrees with the identity provider's, a token from pso dev:token is accepted by the security runtime, certificates are within their dates. Each check is ok/warn/fail/skip with a fix (exit 1 on any fail)

Diagnose the security setup: the static checks, then the key source answers (JWKS fetched as the runtime fetches it), the clock agrees with the identity provider's, a token from pso dev:token is accepted by the security runtime, certificates are within their dates. Each check is ok/warn/fail/skip with a fix (exit 1 on any fail).

## Usage

```text
pso security:doctor [--env development|test|staging|production] [--service <name>] [--offline] [--json]
```

## Flags

| Flag | What it does |
|---|---|
| `--env` | See the usage line and the task guide for this option. |
| `--service` | See the usage line and the task guide for this option. |
| `--offline` | Do not contact the key source (those checks are `skip`). |
| `--json` | See the usage line and the task guide for this option. |

## Examples

```bash
pso security:doctor
pso security:doctor --env production
pso security:doctor --offline --json
```

## What it changes

- Runs the static audit, then contacts the key source the way the runtime does, compares this machine's clock with the identity provider's `Date` header, verifies an in-memory token of the development identity with the security runtime (level 0) and checks certificate dates. Each check is `ok`, `warn`, `fail` or `skip` with a fix.

## Failure cases

- Exit 1 when any check fails. A check that could not be performed is `skip` or `warn`, never `ok`.

## Exit codes

`0` on success, `1` when the command ran and failed. See the [exit code table](cli/index.md#exit-codes).

## See also

- [security/security-configuration](security/security-configuration.md)
