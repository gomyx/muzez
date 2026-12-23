# vered

vered lints GitHub Actions workflows for `cron` schedules that run more often than the platform allows or at overloaded minutes.

## Why
Scheduled workflows at minute 0 are delayed or dropped when GitHub is busy. Expressions shorter than five minutes are silently stretched. Moving the minute and the interval avoids flaky nightly jobs.

## Install
```sh
pip install vered
```

## Usage
```sh
vered .github/workflows
vered --busy-minutes 0,30 nightly.yml
```
```python
from vered import schedule_problems

for f in schedule_problems(".github/workflows"):
    print(f"{f.path}:{f.line} {f.message}")
```
vered returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
Here is one finding from `vered .github/workflows` on a project that has the mistake:
```
nightly.yml:5  cron "0 * * * *" runs at minute 0; scheduled runs at :00 are often delayed
```

## Options
| Flag | What it does |
|---|---|
| `--busy-minutes LIST` | minutes to warn about (default 0) |
| `--min-interval MIN` | smallest allowed interval in minutes |
| `--json` | output findings as JSON |

## In CI
Most teams run vered as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip. vered works well as one step among other linters, because it checks a single thing and says exactly where.
```yaml
- name: vered
  run: vered .github/workflows
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.vered]`, so local runs and CI use the same settings.
```toml
[tool.vered]
busy_minutes = "0,30"
json = true
```

## Limits
It checks syntax and timing only. It cannot tell whether a delayed run actually matters for your job.
