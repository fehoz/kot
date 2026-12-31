# fimuq

fimuq exists because lts checkup on version strings kept going wrong in our scripts.

fimuq - lts checkup for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/kot/releases) and [wiki](https://github.com/fehoz/kot/wiki)

## Motivation

Background. Leading zeros in numeric fields are invalid. On top of that, pre-release versions sort before the release with the same core version.

## Getting it

```sh
npm install github:fehoz/kot
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx fimuq sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N versions |
| `--format ndjson` | one JSON object per finding |

## What it catches

- Build metadata after + is ignored for precedence.
- Numeric pre-release identifiers compare numerically, others lexically.
- A leading v is common in tags but not part of the semver grammar.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Leading zeros in numeric fields are invalid. Pre-release versions sort before the release with the same core version. Build metadata after + is ignored for precedence. Numeric pre-release identifiers compare numerically, others lexically. A leading v is common in tags but not part of the semver grammar. Caret ranges treat 0.x versions differently from 1.x and above.

## Sample output

```
fimuq [pass] version #1: leading zeros in numeric fields are invalid
fimuq [repair] version #2: pre-release versions sort before the release with the same c
fimuq [repair] version #3: build metadata after + is ignored for precedence
fimuq [note] version #4: numeric pre-release identifiers compare numerically, others 
fimuq [pass] version #5: a leading v is common in tags but not part of the semver gra
fimuq [note] version #6: caret ranges treat 0.x versions differently from 1.x and abo
fimuq [repair] version #7: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

fimuq only handles lts checkup for version strings. Anything else is left to other tools.
