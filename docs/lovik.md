# lovik

lovik checks JSON Schema files for `$ref` pointers that do not resolve.

## Why
A schema can look complete while one `$ref` points at a renamed definition. Validators often fail only when a payload reaches that branch, which may be weeks later in production. Resolving every reference up front catches the problem in review.

## Install
```sh
go install github.com/lovik-dev/lovik/cmd/lovik@latest
```

## Usage
```sh
lovik schemas/
lovik --base https://schemas.example.test/ api.schema.json
```
```go
findings, err := lovik.UnresolvedRefs("schemas")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
lovik exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
Here is one finding from `lovik schemas/` on a project that has the mistake:
```
schemas/order.json:44  $ref "#/$defs/LineItem" not found; did you mean "#/$defs/lineItem"?
```

## Options
| Flag | What it does |
|---|---|
| `--base URL` | treat this URL as the root for relative refs |
| `--offline` | never fetch remote refs; report them instead |
| `--draft NAME` | force a draft version such as 2020-12 |

## In CI
Point lovik at a single file while editing, or at the repository root in CI to audit everything at once. Most teams run lovik as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
- name: lovik
  run: lovik schemas/
```

## Configuration
Defaults can live in a `.lovik.toml` file at the repository root, which lovik reads before parsing flags.
```toml
base = "https://schemas.example.test/"
offline = true
```

## Limits
Remote refs are only fetched if you allow it. Dynamic refs (`$dynamicRef`) are checked for syntax only.
