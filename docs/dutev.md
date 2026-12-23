# dutev

dutev checks Python code for `datetime.now()` and `utcnow()` calls that create naive datetimes.

## Why
Naive datetimes have no time zone, so comparing them with aware ones raises errors. Storing them makes daylight saving bugs appear twice a year. `datetime.now(timezone.utc)` avoids the problem.

## Install
```sh
pipx install dutev
```

## Usage
```sh
dutev src/
dutev --allow-tests .
```
```python
from pathlib import Path
from dutev import naive_now

problems = list(naive_now(Path("src")))
print(len(problems), "problems")
```
dutev exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
Given a file with the mistake, `dutev src/` reports:
```
src/billing/cycle.py:41  datetime.utcnow() returns a naive datetime; use datetime.now(timezone.utc)
```

## Options
| Flag | What it does |
|---|---|
| `--allow-tests` | skip files under tests/ |
| `--include-today` | also flag date.today() |
| `--json` | output findings as JSON |

## In CI
dutev is quick enough to run on every push, and it only reads files, so it never changes what it audits. Point dutev at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
dutev:
  stage: test
  script:
    - dutev src/
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.dutev]`, so local runs and CI use the same settings.
```toml
[tool.dutev]
allow_tests = true
include_today = true
json = true
```

## Limits
Aliased imports are tracked only within a file. Values created by libraries are not examined.
