# gegur

gegur checks HTML pages for `rel=canonical` tags that point at a different page, a redirect or a non-indexable URL.

## Why
A wrong canonical tells search engines to index another page instead. Copy-pasted templates often point every page at the home page. The check follows each canonical URL.

## Install
```sh
npm install -g gegur
```

## Usage
```sh
gegur dist/
gegur --base https://example.test dist/blog
```
```javascript
import { badCanonicals } from "gegur";

const report = await badCanonicals("dist");
process.exitCode = report.findings.length ? 1 : 0;
```
gegur exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
Given a file with the mistake, `gegur dist/` reports:
```
dist/pricing.html  canonical points at https://example.test/ (home page)
```

## Options
| Flag | What it does |
|---|---|
| `--base URL` | site origin for relative paths |
| `--fetch` | fetch canonical targets and check status codes |
| `--json` | output findings as JSON |

## In CI
Running gegur in a pull request job keeps these problems out of the main branch without anyone having to remember the rule. gegur is quick enough to run on every push, and it only reads files, so it never changes what it audits.
```yaml
- name: gegur
  run: gegur dist/
```

## Configuration
Defaults can live in a `.gegurrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "base": "https://example.test",
  "fetch": true,
  "json": true
}
```

## Limits
Without --fetch it checks only the HTML.
