# ganax

ganax validates Dockerfile `HEALTHCHECK` instructions for commands that are missing from the final image.

## Why
A healthcheck calling `curl` in a slim image fails every time because curl is not installed. The container is marked unhealthy and orchestrators restart it in a loop. The check compares the command with what earlier stages install.

## Install
```sh
go install codeberg.org/ganax/ganax@latest
```

## Usage
```sh
ganax Dockerfile
ganax --image app:dev Dockerfile
```
```go
findings, err := ganax.HealthcheckBinaries("Dockerfile")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
When ganax detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
Given a file with the mistake, `ganax Dockerfile` reports:
```
Dockerfile:31  HEALTHCHECK uses curl, which is not installed in final stage based on python:3.12-slim
```

## Options
| Flag | What it does |
|---|---|
| `--image TAG` | inspect a built image to confirm binaries |
| `--known FILE` | list binaries known to exist in base images |
| `--json` | output findings as JSON |

## In CI
ganax is quick enough to run on every push, and it only reads files, so it never changes what it audits. Because it only parses the files, ganax gives the same answer on a laptop and on a build server.
```yaml
- name: ganax
  run: ganax Dockerfile
```

## Configuration
Defaults can live in a `.ganax.toml` file at the repository root, which ganax reads before parsing flags.
```toml
image = "app:dev"
json = true
```

## Limits
Without --image it relies on a list of common base images. Shell-form commands are parsed simply.
