# pso infra:consolidate

> Bring the workspace to ONE infrastructure folder, .infra/: move what PSO wrote outside it (infra/dispatch/ before 0.3.1), with --include-custom also the workspace's own files of a root infra/ folder into .infra/custom/, and update the ignore rules so .infra/custom/ can be committed. Without --apply it only reports, including every text file that names a path being moved (--rewrite-references updates them, with backups)

Bring the workspace to ONE infrastructure folder, .infra/: move what PSO wrote outside it (infra/dispatch/ before 0.3.1), with --include-custom also the workspace's own files of a root infra/ folder into .infra/custom/, and update the ignore rules so .infra/custom/ can be committed. Without --apply it only reports, including every text file that names a path being moved (--rewrite-references updates them, with backups).

## Usage

```text
pso infra:consolidate [--apply] [--include-custom] [--rewrite-references] [--json]
```

## Flags

`--apply`, `--include-custom`, `--rewrite-references`, `--json`.

## Examples

```bash
pso infra:consolidate
pso infra:consolidate --apply
pso infra:consolidate --apply --include-custom --rewrite-references
```

## What it changes

- Brings the workspace to one infrastructure folder, `.infra/`. Moves what PSO wrote outside it before 0.3.1 (`infra/dispatch/` -> `.infra/dispatch/`); with `--include-custom`, moves the workspace's own files of a root `infra/` folder into `.infra/custom/`, which is committed.
- Updates the ignore rules to the allow-list: `.infra/` stays out of Git except `.infra/custom/` and `.infra/dispatch/`. Only PSO's own lines of `.gitignore` change.
- Lists every text file that names a path being moved; `--rewrite-references` updates them and keeps a copy of each in `.infra/backups/<run>/`. Database migrations are reported, never rewritten (their checksum is recorded when applied).
- Root folders of the 0.1 commands (`tls/`, `idp/`, `keys/`) are reported and left in place.

## Illustrative output

This sample shows the shape of the result. Names, ports, digests and timings may differ in your workspace.

```text evidence="illustrative"
will    move         infra/dispatch/redis.compose.yml -> .infra/dispatch/redis.compose.yml   local development broker written by pso dispatch:install before 0.3.1
report  custom       infra/production -> .infra/custom/production   the workspace's own infrastructure files: moved with --include-custom
will    ignore-rules .gitignore ignores the whole .infra/ folder (rule from before 0.3.1): .infra/custom/ cannot be committed

Nothing was changed: run again with --apply (2 change(s)).
```

## Failure cases

- A destination that already exists with different content is a conflict: both copies are kept and reported.
- A folder that cannot be renamed and contains a link is refused (PSO_INFRA_CONSOLIDATE_LINK): move it yourself.

## Exit codes

`0` on success, `1` when the command ran and failed. See the [exit code table](cli/index.md#exit-codes).

## See also

- [operations/engine/overview](operations/engine/overview.md)
- [operations/engine/migration](operations/engine/migration.md)
