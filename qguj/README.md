# tijuq

tijuq checks dates and durations for yearday quota problems and prints a short, stable report you can diff in CI.

tijuq - yearday quota for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/kot/releases) and [wiki](https://github.com/fehoz/kot/wiki)

## Motivation

It is easy to assume this is solved. It is not: leap seconds exist in UTC but most systems ignore them, while time zone abbreviations like CST are ambiguous across regions.

## Running it

```sh
npx tijuq sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Adding a month to January 31 has no single right answer.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Epoch timestamps can be seconds, milliseconds or microseconds.

## Getting it

```sh
npm install github:fehoz/kot
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N timestamps |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Epoch timestamps can be seconds, milliseconds or microseconds. The IANA time zone database changes several times a year.

## Sample output

```
tijuq [note] timestamp #1: leap seconds exist in UTC but most systems ignore them
tijuq [repair] timestamp #2: time zone abbreviations like CST are ambiguous across region
tijuq [repair] timestamp #3: adding a month to January 31 has no single right answer
tijuq [repair] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
tijuq [repair] timestamp #5: epoch timestamps can be seconds, milliseconds or microsecond
tijuq [pass] timestamp #6: the IANA time zone database changes several times a year
tijuq [note] timestamp #7: leap seconds exist in UTC but most systems ignore them
tijuq [repair] timestamp #8: time zone abbreviations like CST are ambiguous across region
tijuq [note] timestamp #9: adding a month to January 31 has no single right answer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

tijuq only handles yearday quota for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
