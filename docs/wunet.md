# wunet

wunet reports Python imports that are only used inside type annotations but imported at runtime.

## Why
Runtime imports used only for typing slow startup and can create import cycles that disappear under `if TYPE_CHECKING:`.

## Install
```sh
pip install ./wunet
```

## Usage
```sh
wunet src/
wunet --fix src/
```
```python
from wunet import typing_only_imports
for i in typing_only_imports('src/'):
    print(i.file, i.name)
```
The command exits with 0 when nothing is found, 1 when there are findings and 2 when input cannot be read.

## Example
A typical finding looks like this:
```
src/api/routes.py:3  from models import User  used only in annotations
```

## Options
| Flag | Function |
|---|---|
| `--fix` | move imports under TYPE_CHECKING |
| `--future` | add from __future__ import annotations when needed |
| `--exclude GLOB` | skip matching paths |

String annotations and annotations under `from __future__ import annotations` are both understood.

## Limits
Imports re-exported through __all__ count as runtime use and are not moved.
