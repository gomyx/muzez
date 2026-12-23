# folem

folem is a validator that checks ESLint config files for rules that name plugins not installed.

## Why
ESLint fails at start-up when a rule names a missing plugin. In monorepos, the plugin may be installed in one package and not another. The check lists every missing plugin per config.

## Install
```sh
npm install -g folem
```

## Usage
```sh
folem .
folem --workspaces packages/
```
```javascript
const { missingPlugins } = require("folem");

const findings = await missingPlugins(".");
findings.forEach(f => console.log(`${f.file}:${f.line} ${f.message}`));
```
folem exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
When `folem .` meets this mistake, the report reads:
```
packages/web/.eslintrc.json:9  rule "react-hooks/rules-of-hooks" needs eslint-plugin-react-hooks, not installed
```

## Options
| Flag | What it does |
|---|---|
| `--workspaces DIR` | check each workspace separately |
| `--json` | output findings as JSON |
| `--flat` | read eslint.config.js flat configs |

## In CI
folem needs no network access and no running services, which makes it safe for locked-down build agents. Because it only parses the files, folem gives the same answer on a laptop and on a build server.
```yaml
- repo: local
  hooks:
    - id: folem
      name: folem
      entry: folem .
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.folemrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "workspaces": "packages/",
  "json": true,
  "flat": true
}
```

## Limits
Plugins loaded through shareable configs are resolved only if installed.
