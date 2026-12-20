# pso security:inspect

> Show the effective security configuration of every service with the source of each value: identity (issuer, audience, algorithms, key source), guards and scopes per route, CORS and TLS. Read-only, no network; secrets are shown as their source and size only

Show the effective security configuration of every service with the source of each value: identity (issuer, audience, algorithms, key source), guards and scopes per route, CORS and TLS. Read-only, no network; secrets are shown as their source and size only.

## Usage

```text
pso security:inspect [--env development|test|staging|production] [--service <name>] [--json]
```

## Flags

`--env`, `--service`, `--json`.

## Examples

```bash
pso security:inspect
pso security:inspect --env production --json
pso security:inspect --service orders
```

## What it changes

- Read-only and offline: prints, per service, the effective identity settings with the source of each value, the key source (a key file as its size and SHA-256 fingerprint), guards and scopes per route, CORS and TLS settings. Passwords and private keys appear as their source only.

## Failure cases

- Always exits 0 for a readable workspace: an invalid configuration is shown as `invalid` with its `PSO_SEC_*` issues, so run `pso security:doctor` to fail a pipeline.
- Exit 2 for an unknown `--service`.

## Exit codes

`0` on success, `1` when the command ran and failed. See the [exit code table](cli/index.md#exit-codes).

## See also

- [security/security-configuration](security/security-configuration.md)
