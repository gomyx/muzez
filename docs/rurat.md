# rurat

rurat checks application logs for request IDs missing from lines inside a request.

## Why
Without a request ID on every line, you cannot follow one request through the log. Lines written by background helpers often lose the context. The check finds gaps between start and end markers.

## Install
```sh
npm install -g rurat
```

## Usage
```sh
rurat app.log
rurat --field trace_id --stdin
```
```javascript
const { missingRequestIds } = require("rurat");

const findings = await missingRequestIds("app.log");
findings.forEach(f => console.log(`${f.file}:${f.line} ${f.message}`));
```
rurat returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
Given a file with the mistake, `rurat app.log` reports:
```
app.log:331  line inside request (started line 322) has no request_id
```

## Options
| Flag | What it does |
|---|---|
| `--field NAME` | name of the ID field |
| `--stdin` | read from standard input |
| `--json` | output findings as JSON |

## In CI
A first run of rurat on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear. rurat needs no network access and no running services, which makes it safe for locked-down build agents.
```yaml
- repo: local
  hooks:
    - id: rurat
      name: rurat
      entry: rurat app.log
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.ruratrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "field": "trace_id",
  "stdin": true,
  "json": true
}
```

## Limits
It needs clear start and end lines for each request.
