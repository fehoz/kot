# tesah

tesah checks YAML documents for pipe hotspot problems and prints a short, stable report you can diff in CI.

tesah - pipe hotspot for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/kot/releases) and [wiki](https://github.com/fehoz/kot/wiki)

## Motivation

It is easy to assume this is solved. It is not: YAML 1.1 and 1.2 disagree on octal literals and boolean spellings, while anchors and aliases can expand exponentially (the billion laughs pattern).

## Getting it

```sh
npm install github:fehoz/kot
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx tesah sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N documents |

## What it catches

- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- A document can hold several streams separated by ---.
- Tabs are not allowed for indentation, only spaces.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Malformed documents are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Anchors and aliases can expand exponentially (the billion laughs pattern). The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. A document can hold several streams separated by ---. Tabs are not allowed for indentation, only spaces. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Sample output

```
tesah [pass] document #1: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
tesah [repair] document #2: anchors and aliases can expand exponentially (the billion la
tesah [repair] document #3: the Norway problem: unquoted NO, off and y become booleans u
tesah [repair] document #4: a document can hold several streams separated by ---
tesah [pass] document #5: tabs are not allowed for indentation, only spaces
tesah [repair] document #6: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
tesah [note] document #7: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
tesah [pass] document #8: anchors and aliases can expand exponentially (the billion la
tesah [pass] document #9: the Norway problem: unquoted NO, off and y become booleans u
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
