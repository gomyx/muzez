# logan

logan audits lockfiles for packages resolved from git URLs or tarball links instead of the registry.

## Why
Git dependencies skip the registry's integrity checks and can change if a tag moves. They often come from a temporary fork that never got removed. The audit lists every non-registry source.

## Install
```sh
pnpm add -D logan
```

## Usage
```sh
logan package-lock.json
logan pnpm-lock.yaml yarn.lock
```
```javascript
import { nonRegistrySources } from "logan";

const report = await nonRegistrySources("package-lock.json");
process.exitCode = report.findings.length ? 1 : 0;
```
logan exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
Here is one finding from `logan package-lock.json` on a project that has the mistake:
```
package-lock.json: left-pad resolved from git+https://github.com/someone/left-pad.git#main
```

## Options
| Flag | What it does |
|---|---|
| `--allow PREFIX` | accept sources with this URL prefix |
| `--json` | output findings as JSON |
| `--require-sha` | accept git sources only when pinned to a commit |

## In CI
Point logan at a single file while editing, or at the repository root in CI to audit everything at once. Most teams run logan as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
- name: logan
  run: logan package-lock.json
```

## Configuration
Defaults can live in a `.loganrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "json": true,
  "require_sha": true
}
```

## Limits
Each lockfile format is parsed with its own rules. Bun lockfiles are not supported yet.
