# donog

donog is a TypeScript utility that inspects dates and durations for civil hotspot issues and returns a precise exit code.

donog - civil hotspot for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/kot/releases) and [wiki](https://github.com/fehoz/kot/wiki)

## Getting it

```sh
npm install github:fehoz/kot
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx donog sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N timestamps |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Motivation

Background. The IANA time zone database changes several times a year. On top of that, leap seconds exist in UTC but most systems ignore them.

## What it catches

- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Time zone abbreviations like CST are ambiguous across regions.
- Adding a month to January 31 has no single right answer.
- Epoch timestamps can be seconds, milliseconds or microseconds.

## Questions

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
donog [pass] timestamp #1: the IANA time zone database changes several times a year
donog [repair] timestamp #2: leap seconds exist in UTC but most systems ignore them
donog [note] timestamp #3: ISO 8601 allows week dates and ordinal dates as well as cale
donog [pass] timestamp #4: time zone abbreviations like CST are ambiguous across region
donog [repair] timestamp #5: adding a month to January 31 has no single right answer
donog [pass] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
donog [note] timestamp #7: the IANA time zone database changes several times a year
donog [pass] timestamp #8: leap seconds exist in UTC but most systems ignore them
donog [repair] timestamp #9: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
