# dusev

dusev is a linter that detects Docker Compose services that bind-mount the Docker socket.

## Why
Mounting `/var/run/docker.sock` gives the container full control of the host. It often comes from a monitoring example that was copied without thought. Listing such mounts helps decide which ones are really needed.

## Install
```sh
python -m pip install --user dusev
```

## Usage
```sh
dusev compose.yaml
dusev --allow traefik compose/
```
```python
from pathlib import Path
from dusev import socket_mounts

problems = list(socket_mounts(Path("compose.yaml")))
print(len(problems), "problems")
```
Problems make dusev exit with 1, and the summary line at the end counts them by rule. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
A run of `dusev compose.yaml` that catches the mistake shows:
```
compose.yaml:61  service "dashboard" mounts /var/run/docker.sock read-write
```

## Options
| Flag | What it does |
|---|---|
| `--allow SERVICE` | accept the mount for a reviewed service |
| `--readonly-ok` | accept :ro socket mounts |
| `--json` | emit findings as JSON |

## In CI
dusev is quick enough to run on every push, and it only reads files, so it never changes what it audits. Point dusev at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
dusev:
  stage: test
  script:
    - dusev compose.yaml
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.dusev]`, so local runs and CI use the same settings.
```toml
[tool.dusev]
allow = "traefik"
readonly_ok = true
json = true
```

## Limits
Read-only mounts still allow many dangerous calls. Mounts set through env variables are expanded only when defined.
