# perav

perav checks git repositories for tracked files that are also matched by `.gitignore`.

## Why
Files committed before an ignore rule was added keep being tracked. Their changes still show up and leak into commits. The check lists them so they can be removed with `git rm --cached`.

## Install
```sh
npm install --save-dev perav
```

## Usage
```sh
perav .
perav --path build/
```
```typescript
import { trackedIgnored } from "perav";

for (const f of await trackedIgnored(".")) {
  console.warn(f.rule, f.location, f.message);
}
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps perav easy to wire into scripts. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
Here is one finding from `perav .` on a project that has the mistake:
```
dist/bundle.js is tracked but matches .gitignore:4 "dist/"
```

## Options
| Flag | What it does |
|---|---|
| `--path DIR` | only check under this directory |
| `--fix` | print git rm --cached commands |
| `--json` | output findings as JSON |

## In CI
perav is quick enough to run on every push, and it only reads files, so it never changes what it audits. Point perav at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
perav:
  stage: test
  script:
    - perav .
```

## Configuration
Defaults can live in a `.peravrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "path": "build/",
  "fix": true,
  "json": true
}
```

## Limits
It honours nested .gitignore files and info/exclude. Global excludes are read from git config.
