# muzez

Small TypeScript command for v prefix across version strings, written so the output can be committed and diffed.

muzez - v prefix for version strings, in TypeScript

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Running it

```sh
npx muzez sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 4 unreadable input.

## Motivation

The short version: leading zeros in numeric fields are invalid. Also, caret ranges treat 0.x versions differently from 1.x and above.

## Getting it

```sh
npm install github:gomyx/muzez
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Pre-release versions sort before the release with the same core version.
- Build metadata after + is ignored for precedence.
- A leading v is common in tags but not part of the semver grammar.
- Numeric pre-release identifiers compare numerically, others lexically.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N versions |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Malformed versions are flagged, not repaired.

## Questions

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Leading zeros in numeric fields are invalid. Caret ranges treat 0.x versions differently from 1.x and above. Pre-release versions sort before the release with the same core version. Build metadata after + is ignored for precedence. A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically.

## Sample output

```
muzez [repair] version #1: leading zeros in numeric fields are invalid
muzez [pass] version #2: caret ranges treat 0.x versions differently from 1.x and abo
muzez [note] version #3: pre-release versions sort before the release with the same c
muzez [repair] version #4: build metadata after + is ignored for precedence
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Docs files

- https://raw.githubusercontent.com/gomyx/muzez/main/docs/vokun.md
- https://raw.githubusercontent.com/fehoz/ceqap/main/docs/dogis.md
- https://raw.githubusercontent.com/fehoz/cojoz/main/docs/pidox.md
- https://raw.githubusercontent.com/fehoz/vajaw/main/docs/korel.md
