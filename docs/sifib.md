# sifib

sifib checks systemd `EnvironmentFile` references for files that are missing or world-readable.

## Why
A missing environment file stops the service unless the path starts with `-`. A world-readable one exposes secrets to every local user. The check reports both.

## Install
```sh
python -m pip install --user sifib
```

## Usage
```sh
sifib /etc/systemd/system
sifib --root / units/
```
```python
from pathlib import Path
from sifib import env_files

problems = list(env_files(Path("/etc/systemd/system")))
print(len(problems), "problems")
```
sifib exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
Here is one finding from `sifib /etc/systemd/system` on a project that has the mistake:
```
api.service:7  EnvironmentFile=/etc/api/secrets.env is mode 0644; readable by all users
```

## Options
| Flag | What it does |
|---|---|
| `--root DIR` | filesystem root |
| `--json` | output findings as JSON |
| `--optional-ok` | skip paths prefixed with - |

## In CI
Most teams run sifib as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip. Because it only parses the files, sifib gives the same answer on a laptop and on a build server.
```yaml
sifib:
  stage: test
  script:
    - sifib /etc/systemd/system
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.sifib]`, so local runs and CI use the same settings.
```toml
[tool.sifib]
root = "/"
json = true
optional_ok = true
```

## Limits
File ownership is checked as well as mode.
