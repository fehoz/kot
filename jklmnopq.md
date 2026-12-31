# cibit

I wrote cibit after the third time lunar sweep in dates and durations broke a release; it is one TypeScript file.

cibit - lunar sweep for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/kot/releases) and [wiki](https://github.com/fehoz/kot/wiki)

## Getting it

```sh
npm install github:fehoz/kot
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx cibit sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N timestamps |

## Motivation

It is easy to assume this is solved. It is not: the IANA time zone database changes several times a year, while leap seconds exist in UTC but most systems ignore them.

## What it catches

- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Adding a month to January 31 has no single right answer.
- Time zone abbreviations like CST are ambiguous across regions.
- Epoch timestamps can be seconds, milliseconds or microseconds.

## Questions

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer. Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
cibit [pass] timestamp #1: the IANA time zone database changes several times a year
cibit [repair] timestamp #2: leap seconds exist in UTC but most systems ignore them
cibit [repair] timestamp #3: ISO 8601 allows week dates and ordinal dates as well as cale
cibit [repair] timestamp #4: adding a month to January 31 has no single right answer
cibit [repair] timestamp #5: time zone abbreviations like CST are ambiguous across region
cibit [note] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
cibit [note] timestamp #7: the IANA time zone database changes several times a year
cibit [repair] timestamp #8: leap seconds exist in UTC but most systems ignore them
cibit [pass] timestamp #9: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
