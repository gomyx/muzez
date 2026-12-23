# pazit

pazit is a validator that checks SQLite databases and schema files for tables declared without `STRICT` that hold mixed types.

## Why
SQLite stores whatever you give it, so a number column can hold text after a bad import. Queries then sort and compare in confusing ways. The check scans columns for values whose storage class does not match the declared type.

## Install
```sh
cargo install pazit
```

## Usage
```sh
pazit app.db
pazit --sample 10000 data/*.sqlite
```
```rust
let findings = pazit::mixed_types("app.db")?;
for f in &findings {
    eprintln!("{}:{} {}", f.path, f.line, f.message);
}
```
A non-zero exit from pazit means it detected at least one problem, so a CI step fails without extra glue. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
Given a file with the mistake, `pazit app.db` reports:
```
app.db: orders.amount declared REAL; 312 rows store TEXT (e.g. "12,50")
```

## Options
| Flag | What it does |
|---|---|
| `--sample N` | rows to sample per table |
| `--tables LIST` | only check these tables |
| `--json` | output findings as JSON |

## In CI
Point pazit at a single file while editing, or at the repository root in CI to audit everything at once. A first run of pazit on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear.
```yaml
- name: pazit
  run: pazit app.db
```

## Configuration
Defaults can live in a `.pazit.toml` file at the repository root, which pazit reads before parsing flags.
```toml
sample = 10000
json = true
```

## Limits
Sampling can miss rare values. Use a large sample on critical tables.
