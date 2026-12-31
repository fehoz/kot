# zirap

zirap is a TypeScript utility that inspects measured quantities for baud catalog issues and returns a precise exit code.

zirap - baud catalog for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/kot/releases) and [wiki](https://github.com/fehoz/kot/wiki)

## Running it

```sh
npx zirap sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: dimensionless ratios still need a stated base to compare. Also, floating-point rounding makes repeated unit conversion drift.

## Getting it

```sh
npm install github:fehoz/kot
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- US customary and imperial gallons differ by about 20 percent.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. US customary and imperial gallons differ by about 20 percent. KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Sample output

```
zirap [repair] quantity #1: dimensionless ratios still need a stated base to compare
zirap [repair] quantity #2: floating-point rounding makes repeated unit conversion drift
zirap [note] quantity #3: the abbreviation m can mean metre or minute depending on con
zirap [pass] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
zirap [note] quantity #5: US customary and imperial gallons differ by about 20 percent
zirap [note] quantity #6: kB means 1000 bytes and KiB means 1024, and tools mix them f
zirap [repair] quantity #7: dimensionless ratios still need a stated base to compare
zirap [note] quantity #8: floating-point rounding makes repeated unit conversion drift
zirap [note] quantity #9: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
