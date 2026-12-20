# pso security:init

> Write the identity provider of the orchestrator (issuer, audience, key source) into its pso.config.json, or pso.config.<env>.json with --env, after validating the result with the security runtime's loader. Refuses to replace existing settings without --force; never writes key material or credentials

Write the identity provider of the orchestrator (issuer, audience, key source) into its pso.config.json, or pso.config.<env>.json with --env, after validating the result with the security runtime's loader. Refuses to replace existing settings without --force; never writes key material or credentials.

## Usage

```text
pso security:init --issuer <url> --audience <name[,name]> (--jwks-uri <url> | --public-key-file <path>) [--algorithms ES256,RS256] [--trusted-hosts <host,host>] [--env development|test|staging|production] [--service <orchestrator>] [--force] [--dry-run] [--json]
```

## Flags

| Flag | What it does |
|---|---|
| `--issuer` | See the usage line and the task guide for this option. |
| `--audience` | See the usage line and the task guide for this option. |
| `--jwks-uri` | See the usage line and the task guide for this option. |
| `--public-key-file` | See the usage line and the task guide for this option. |
| `--algorithms` | See the usage line and the task guide for this option. |
| `--trusted-hosts` | See the usage line and the task guide for this option. |
| `--env` | Write `pso.config.<env>.json` instead of `pso.config.json`. |
| `--service` | The orchestrator, when the workspace has several. |
| `--force` | Replace identity settings the file already declares. |
| `--dry-run` | Validate and show the result without writing. |
| `--json` | See the usage line and the task guide for this option. |

## Examples

```bash
pso security:init --env production --issuer https://idp.example.com/realms/main --audience shop --jwks-uri https://idp.example.com/realms/main/protocol/openid-connect/certs --dry-run
pso security:init --issuer https://idp.example.com/ --audience shop --public-key-file keys/idp.public.pem
pso security:init --env production --issuer ${env:IDP_ISSUER} --audience shop --jwks-uri ${env:IDP_JWKS_URI} --force
```

## What it changes

- Writes `security.authentication.issuer`, `.audience`, the key source (`jwks.uri` or `publicKey.file`) and optionally `.algorithms` and `jwks.trustedHosts` into the orchestrator's `pso.config.json` (or `pso.config.<env>.json` with `--env`); every other setting of the file is kept, the legacy `security.jwt.*` block is removed.
- The result is validated with the security runtime's own loader before anything is written; an invalid result writes nothing.

## Failure cases

- Refuses (exit 1) to replace existing identity settings without `--force`.
- Refuses a private key file, PEM text, credentials in the JWKS URL and the development issuer (`urn:pso:dev:`).
- Without any identity flag it explains where the identity comes from instead (`pso dev` in level 0, `pso.infra.json` otherwise) and exits 2.

## Exit codes

`0` on success, `1` when the command ran and failed. See the [exit code table](cli/index.md#exit-codes).

## See also

- [security/security-configuration](security/security-configuration.md)
