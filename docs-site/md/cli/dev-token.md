# pso dev:token

> Sign a development access token for the services `pso dev` starts in a workspace without pso.infra.json (level 0). Default: every scope the orchestrator's routes require, subject "dev", valid 1 hour

Sign a development access token for the services `pso dev` starts in a workspace without pso.infra.json (level 0). Default: every scope the orchestrator's routes require, subject "dev", valid 1 hour.

## Usage

```text
pso dev:token [--scopes a,b] [--sub <name>] [--ttl <seconds>] [--json]
```

## Flags

| Flag | What it does |
|---|---|
| `--scopes` | Comma-separated scopes instead of every route scope. |
| `--sub` | The token subject (default dev). |
| `--ttl` | Lifetime in seconds, 60 to 86400 (default 3600). |
| `--json` | Print the token with its issuer, audience, scopes and expiry. |

## Examples

```bash
pso dev:token
pso dev:token --scopes products:read
pso dev:token --sub alice --ttl 600
pso dev:token --json
```

## What it changes

- Signs an ES256 access token with the workspace's development key (`.infra/identity/dev/`, created on first use, never committed): the key `pso dev` gives the services of a workspace without `pso.infra.json`.
- By default the token carries every scope the orchestrator's routes require, for the subject `dev`, valid one hour; only the token is printed, so `TOKEN=$(pso dev:token)` captures it.

## Verify the result

- Call a protected route with `authorization: Bearer <token>` while `pso dev` runs: `401` means no or a wrong token, `403` a missing scope.

## Failure cases

- Refused when the workspace has `pso.infra.json`: tokens then come from the identity provider declared there (`pso infra:token --user <name>` for pso-dev, or Keycloak).
- `--ttl` accepts 60 to 86400 seconds; a scope is letters, digits and `: . _ -`.

## Exit codes

`0` on success, `1` when the command ran and failed. See the [exit code table](cli/index.md#exit-codes).

## See also

- [getting-started/running](getting-started/running.md)
