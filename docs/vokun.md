# vokun

vokun audits shell scripts for `eval` on variables and command substitution with user input.

## Why
`eval "$1"` runs whatever text the caller passes. Scripts called from CI or web hooks can be abused this way. The audit flags each eval and its input.

## Install
```sh
python -m pip install --user vokun
```

## Usage
```sh
vokun scripts/
vokun hooks/
```
```python
import vokun

report = vokun.risky_eval("scripts")
if report.findings:
    raise SystemExit(report.summary())
```
vokun returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
When `vokun scripts/` meets this mistake, the report reads:
```
hooks/post-receive:18  eval "$REF_CMD" evaluates a value built from input
```

## Options
| Flag | What it does |
|---|---|
| `--json` | output findings as JSON |
| `--all` | flag every eval |
| `--format sarif` | write a SARIF report |

## In CI
A first run of vokun on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear. Point vokun at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
- name: vokun
  run: vokun scripts/
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.vokun]`, so local runs and CI use the same settings.
```toml
[tool.vokun]
json = true
all = true
```

Findings from vokun are sorted by file and line, so the same input always gives the same report.

## Limits
Data flow is tracked within one file only.
