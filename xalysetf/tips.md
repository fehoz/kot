# xiwuh

xiwuh is a TypeScript utility that inspects dates and durations for millisec review issues and returns a precise exit code.

xiwuh - millisec review for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/kot/releases) and [wiki](https://github.com/fehoz/kot/wiki)

## Motivation

It is easy to assume this is solved. It is not: leap seconds exist in UTC but most systems ignore them, while ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Getting it

```sh
npm install github:fehoz/kot
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx xiwuh sample.time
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
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N timestamps |

## What it catches

- The IANA time zone database changes several times a year.
- Adding a month to January 31 has no single right answer.
- Time zone abbreviations like CST are ambiguous across regions.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year. Adding a month to January 31 has no single right answer. Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
xiwuh [pass] timestamp #1: leap seconds exist in UTC but most systems ignore them
xiwuh [note] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
xiwuh [note] timestamp #3: the IANA time zone database changes several times a year
xiwuh [note] timestamp #4: adding a month to January 31 has no single right answer
xiwuh [pass] timestamp #5: time zone abbreviations like CST are ambiguous across region
xiwuh [repair] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
xiwuh [repair] timestamp #7: leap seconds exist in UTC but most systems ignore them
xiwuh [repair] timestamp #8: ISO 8601 allows week dates and ordinal dates as well as cale
xiwuh [pass] timestamp #9: the IANA time zone database changes several times a year
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
