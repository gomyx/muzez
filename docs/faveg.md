# faveg

faveg detects personal data such as emails, phone numbers and card numbers in log files.

## Why
Logging a full request body often writes customer data into systems with weak access control. Privacy laws treat logs like any other storage. The check scans logs and reports the field and line.

## Install
```sh
pipx install faveg
```

## Usage
```sh
faveg logs/*.log
faveg --types email,card --sample 100000 app.log
```
```python
from pathlib import Path
from faveg import pii_in_logs

problems = list(pii_in_logs(Path("logs")))
print(len(problems), "problems")
```
faveg returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
Given a file with the mistake, `faveg logs/*.log` reports:
```
logs/api.log:2201  field "body.email" contains an email address
```

## Options
| Flag | What it does |
|---|---|
| `--types LIST` | kinds of data to look for |
| `--sample N` | only read the first N lines |
| `--json` | output findings as JSON |

## In CI
Because it only parses the files, faveg gives the same answer on a laptop and on a build server. faveg works well as one step among other linters, because it checks a single thing and says exactly where.
```yaml
faveg:
  stage: test
  script:
    - faveg logs/*.log
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.faveg]`, so local runs and CI use the same settings.
```toml
[tool.faveg]
types = "email,card"
sample = 100000
json = true
```

## Limits
Pattern matching misses unusual formats. Card numbers are confirmed with a Luhn check.
