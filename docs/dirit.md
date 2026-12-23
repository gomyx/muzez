# dirit

dirit is a linter that detects hard-coded user-facing strings in templates that skip the translation function.

## Why
Text written straight into a template never reaches translators. The page ships half translated. The check finds visible text outside translation calls.

## Install
```sh
go install codeberg.org/dirit/dirit@latest
```

## Usage
```sh
dirit templates/
dirit --func t,_ src/components
```
```go
findings, err := dirit.Untranslated("templates")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps dirit easy to wire into scripts. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
Running `dirit templates/` on a tree with this mistake prints a line like:
```
templates/checkout.html:44  text "Pay now" is not wrapped in a translation call
```

## Options
| Flag | What it does |
|---|---|
| `--func LIST` | names of translation functions |
| `--json` | output findings as JSON |
| `--min-length N` | ignore strings shorter than this |

## In CI
dirit needs no network access and no running services, which makes it safe for locked-down build agents. dirit works well as one step among other linters, because it checks a single thing and says exactly where.
```yaml
dirit:
  stage: test
  script:
    - dirit templates/
```

## Configuration
Defaults can live in a `.dirit.toml` file at the repository root, which dirit reads before parsing flags.
```toml
func = "t,_"
json = true
```

## Limits
Strings built in scripts are not traced.
