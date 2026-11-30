# pso doctor

> Check the local toolchain: Node, Java/Maven for Spring Boot, Docker, and the tools of every native runtime (.NET, PHP/Composer, Python/uv) with the pinned toolchain image as the fallback. Nothing is installed

Check the local toolchain: Node, Java/Maven for Spring Boot, Docker, and the tools of every native runtime (.NET, PHP/Composer, Python/uv) with the pinned toolchain image as the fallback. Nothing is installed.

## Usage

```text
pso doctor [--json]
```

## Flags

`--json`.

## Examples

```bash
pso doctor
pso doctor --json
```

## Failure cases

- A failed toolchain check names the missing local tool; it does not install it for you.

## Exit codes

`0` on success, `1` when the command ran and failed. See the [exit code table](cli/index.md#exit-codes).

## See also

- [getting-started/requirements](getting-started/requirements.md)
