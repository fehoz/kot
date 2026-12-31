# zeces

zeces exists because walltime hotspot on dates and durations kept going wrong in our scripts.

zeces - walltime hotspot for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/kot/releases) and [wiki](https://github.com/fehoz/kot/wiki)

## Motivation

The short version: ISO 8601 allows week dates and ordinal dates as well as calendar dates. Also, time zone abbreviations like CST are ambiguous across regions.

## Getting it

```sh
npm install github:fehoz/kot
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx zeces sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N timestamps |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Leap seconds exist in UTC but most systems ignore them.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- The IANA time zone database changes several times a year.
- Adding a month to January 31 has no single right answer.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

ISO 8601 allows week dates and ordinal dates as well as calendar dates. Time zone abbreviations like CST are ambiguous across regions. Leap seconds exist in UTC but most systems ignore them. Epoch timestamps can be seconds, milliseconds or microseconds. The IANA time zone database changes several times a year. Adding a month to January 31 has no single right answer.

## Sample output

```
zeces [note] timestamp #1: ISO 8601 allows week dates and ordinal dates as well as cale
zeces [note] timestamp #2: time zone abbreviations like CST are ambiguous across region
zeces [repair] timestamp #3: leap seconds exist in UTC but most systems ignore them
zeces [pass] timestamp #4: epoch timestamps can be seconds, milliseconds or microsecond
zeces [pass] timestamp #5: the IANA time zone database changes several times a year
zeces [repair] timestamp #6: adding a month to January 31 has no single right answer
zeces [repair] timestamp #7: ISO 8601 allows week dates and ordinal dates as well as cale
zeces [repair] timestamp #8: time zone abbreviations like CST are ambiguous across region
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
