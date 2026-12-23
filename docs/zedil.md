# zedil

zedil is a linter that detects CI steps that pipe a downloaded script straight into a shell.

## Why
`curl ... | bash` runs whatever the server returns at that moment. A compromised or moved URL changes your build with no record in git. Downloading, checking a hash and then running is easy to adopt.

## Install
```sh
pipx install zedil
```

## Usage
```sh
zedil .github/workflows/
zedil .gitlab-ci.yml Dockerfile ci/*.sh
```
```python
import zedil

report = zedil.pipe_to_shell(".")
if report.findings:
    raise SystemExit(report.summary())
```
zedil exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
Given a file with the mistake, `zedil .github/workflows/` reports:
```
ci/setup.sh:12  curl -fsSL https://get.example.test | sh runs remote code without a checksum
```

## Options
| Flag | What it does |
|---|---|
| `--allow-host HOST` | trust a host you mirror yourself |
| `--include-docker` | also scan Dockerfile RUN lines |
| `--json` | emit findings as JSON |

## In CI
zedil works well as one step among other linters, because it checks a single thing and says exactly where. zedil needs no network access and no running services, which makes it safe for locked-down build agents.
```yaml
- repo: local
  hooks:
    - id: zedil
      name: zedil
      entry: zedil .github/workflows/
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.zedil]`, so local runs and CI use the same settings.
```toml
[tool.zedil]
include_docker = true
json = true
```

## Limits
Variants that use process substitution are detected, but obfuscated commands are not. It cannot verify any hash you add.
