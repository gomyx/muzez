# limin

limin detects form inputs in HTML that have no associated label.

## Why
An input with only placeholder text has no name for screen readers. The placeholder also disappears once the user types. The check matches inputs with labels, aria-label and aria-labelledby.

## Install
```sh
npm install --save-dev limin
```

## Usage
```sh
limin dist/
limin --components src/components
```
```javascript
const { unlabelledInputs } = require("limin");

const findings = await unlabelledInputs("dist");
findings.forEach(f => console.log(`${f.file}:${f.line} ${f.message}`));
```
limin returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
When `limin dist/` meets this mistake, the report reads:
```
dist/signup.html:41  <input type="email"> has no label, aria-label or aria-labelledby
```

## Options
| Flag | What it does |
|---|---|
| `--components DIR` | also scan JSX and Vue templates |
| `--json` | output findings as JSON |
| `--hidden-ok` | skip hidden inputs |

## In CI
limin works well as one step among other linters, because it checks a single thing and says exactly where. Because it only parses the files, limin gives the same answer on a laptop and on a build server.
```yaml
- repo: local
  hooks:
    - id: limin
      name: limin
      entry: limin dist/
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.liminrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "components": "src/components",
  "json": true,
  "hidden_ok": true
}
```

## Limits
Labels set by scripts at run time are not seen.
