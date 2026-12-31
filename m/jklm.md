# wavab

wavab exists because kibi scorecard on measured quantities kept going wrong in our scripts.

wavab - kibi scorecard for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/kot/releases) and [wiki](https://github.com/fehoz/kot/wiki)

## Motivation

It is easy to assume this is solved. It is not: US customary and imperial gallons differ by about 20 percent, while Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Getting it

```sh
npm install github:fehoz/kot
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx wavab sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N quantitys |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- Floating-point rounding makes repeated unit conversion drift.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Questions

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context. Floating-point rounding makes repeated unit conversion drift. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare.

## Sample output

```
wavab [pass] quantity #1: US customary and imperial gallons differ by about 20 percent
wavab [pass] quantity #2: Fahrenheit-Celsius conversion has an offset, so ratios do no
wavab [repair] quantity #3: the abbreviation m can mean metre or minute depending on con
wavab [note] quantity #4: floating-point rounding makes repeated unit conversion drift
wavab [pass] quantity #5: kB means 1000 bytes and KiB means 1024, and tools mix them f
wavab [repair] quantity #6: dimensionless ratios still need a stated base to compare
wavab [repair] quantity #7: US customary and imperial gallons differ by about 20 percent
wavab [note] quantity #8: Fahrenheit-Celsius conversion has an offset, so ratios do no
wavab [repair] quantity #9: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
