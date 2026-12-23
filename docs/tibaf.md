# tibaf

tibaf is a linter that checks SQL migrations for `ALTER TABLE ... ADD COLUMN ... NOT NULL` without a default on existing tables.

## Why
On a table that already has rows, this statement fails or rewrites the whole table under a lock. Teams find out during the deploy, with traffic waiting. Adding a default or splitting into steps avoids it.

## Install
```sh
pipx install tibaf
```

## Usage
```sh
tibaf migrations/
tibaf --dialect mysql db/migrate/
```
```python
from pathlib import Path
from tibaf import not_null_adds

problems = list(not_null_adds(Path("migrations")))
print(len(problems), "problems")
```
Problems make tibaf exit with 1, and the summary line at the end counts them by rule. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
Given a file with the mistake, `tibaf migrations/` reports:
```
migrations/0042_orders.sql:3  ADD COLUMN region text NOT NULL with no DEFAULT on existing table orders
```

## Options
| Flag | What it does |
|---|---|
| `--dialect NAME` | postgres, mysql or sqlite rules |
| `--new-tables-ok` | skip tables created in the same migration |
| `--json` | output findings as JSON |

## In CI
tibaf is quick enough to run on every push, and it only reads files, so it never changes what it audits. tibaf needs no network access and no running services, which makes it safe for locked-down build agents.
```yaml
tibaf:
  stage: test
  script:
    - tibaf migrations/
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.tibaf]`, so local runs and CI use the same settings.
```toml
[tool.tibaf]
dialect = "mysql"
new_tables_ok = true
json = true
```

## Limits
It cannot see table sizes. Small tables are flagged too, so use your judgment.
