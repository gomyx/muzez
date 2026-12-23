# pobif

pobif is a linter that detects Python classes overriding `__eq__` without `__hash__`.

## Why
Defining `__eq__` sets `__hash__` to None, so instances can no longer go in sets or be dict keys. The error shows up far from the class. The check reports the class and how it is used.

## Install
```sh
pipx install pobif
```

## Usage
```sh
pobif src/
pobif models/
```
```python
from pathlib import Path
from pobif import eq_without_hash

problems = list(eq_without_hash(Path("src")))
print(len(problems), "problems")
```
When pobif detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
A run of `pobif src/` that catches the mistake shows:
```
src/domain/money.py:10  class Money defines __eq__ but not __hash__; instances are now unhashable
```

## Options
| Flag | What it does |
|---|---|
| `--dataclasses` | also check dataclasses with eq=True and frozen=False |
| `--json` | output findings as JSON |
| `--quiet` | print only counts |

## In CI
pobif works well as one step among other linters, because it checks a single thing and says exactly where. Running pobif in a pull request job keeps these problems out of the main branch without anyone having to remember the rule.
```yaml
pobif:
  stage: test
  script:
    - pobif src/
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.pobif]`, so local runs and CI use the same settings.
```toml
[tool.pobif]
dataclasses = true
json = true
quiet = true
```

## Limits
Inherited hash methods are followed within the project. Third-party base classes are assumed hashable.
