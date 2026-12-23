# budex

budex lists GitHub Actions workflow steps that use an action pinned to a branch instead of a tag or commit.

## Why
An action referenced as `@main` can change under the workflow at any time, which makes builds unreproducible and widens the supply-chain surface.

## Install
```sh
pip install ./budex
```

## Usage
```sh
budex .github/workflows
budex --require-sha .github/workflows
```
```python
from budex import unpinned_actions
for a in unpinned_actions('.github/workflows'):
    print(a.file, a.uses)
```
The command exits with 0 when nothing is found, 1 when there are findings and 2 when input cannot be read.

## Example
A typical finding looks like this:
```
.github/workflows/ci.yml:24  uses: someorg/setup-tool@main  pinned to a branch
```

## Options
| Flag | Function |
|---|---|
| `--require-sha` | accept only full commit SHAs |
| `--allow OWNERS` | owners whose actions may use tags |
| `--json` | report as JSON |

Local actions (paths starting with ./) and docker:// references are skipped.

## Limits
Reusable workflows called with uses: at job level are checked the same way as step actions.
