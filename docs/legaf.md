# legaf

legaf checks Go code for goroutines that capture a loop variable in modules built with Go versions before 1.22.

## Why
Before Go 1.22, every iteration shared one loop variable. Goroutines started in a loop all saw the last value. Modules still on old `go` directives keep that behaviour.

## Install
```sh
go install codeberg.org/legaf/legaf@latest
```

## Usage
```sh
legaf ./...
legaf --go 1.21 ./pkg/...
```
```go
findings, err := legaf.LoopCapture("./...")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
A non-zero exit from legaf means it detected at least one problem, so a CI step fails without extra glue. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
A run of `legaf ./...` that catches the mistake shows:
```
pkg/fanout/run.go:23  goroutine captures loop variable "job"; go.mod declares go 1.20
```

## Options
| Flag | What it does |
|---|---|
| `--go VERSION` | assume this language version |
| `--json` | output findings as JSON |
| `--defer` | also check deferred closures |

## In CI
legaf needs no network access and no running services, which makes it safe for locked-down build agents. A first run of legaf on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear.
```yaml
- name: legaf
  run: legaf ./...
```

## Configuration
Defaults can live in a `.legaf.toml` file at the repository root, which legaf reads before parsing flags.
```toml
go = "1.21"
json = true
defer = true
```

## Limits
It reads the go directive from go.mod. Code built with newer versions is skipped.
