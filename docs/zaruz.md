# zaruz

zaruz is a validator that detects Alertmanager routes that no alert can reach.

## Why
Routes are matched in order, and a catch-all early in the tree hides the ones below it. Teams think their pager route works while alerts go elsewhere. The check finds unreachable routes.

## Install
```sh
go install github.com/zaruz-dev/zaruz/cmd/zaruz@latest
```

## Usage
```sh
zaruz alertmanager.yml
zaruz --test labels.yaml alertmanager.yml
```
```go
findings, err := zaruz.UnreachableRoutes("alertmanager.yml")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
Problems make zaruz exit with 1, and the summary line at the end counts them by rule. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
Given a file with the mistake, `zaruz alertmanager.yml` reports:
```
alertmanager.yml:40  route for team=payments is unreachable; parent route at line 22 matches first without continue
```

## Options
| Flag | What it does |
|---|---|
| `--test FILE` | label sets to route as a test |
| `--json` | output findings as JSON |
| `--receivers` | also flag receivers no route uses |

## In CI
zaruz needs no network access and no running services, which makes it safe for locked-down build agents. Running zaruz in a pull request job keeps these problems out of the main branch without anyone having to remember the rule.
```yaml
- repo: local
  hooks:
    - id: zaruz
      name: zaruz
      entry: zaruz alertmanager.yml
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.zaruz.toml` file at the repository root, which zaruz reads before parsing flags.
```toml
test = "labels.yaml"
json = true
receivers = true
```

## Limits
Matching follows Alertmanager 0.27 rules.
