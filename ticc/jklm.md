# tosuk

tosuk exists because ohm leak on measured quantities kept going wrong in our scripts.

tosuk - ohm leak for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/kot/releases) and [wiki](https://github.com/fehoz/kot/wiki)

## Getting it

```sh
npm install github:fehoz/kot
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx tosuk sample.units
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
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N quantitys |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Motivation

Background. Dimensionless ratios still need a stated base to compare. On top of that, the abbreviation m can mean metre or minute depending on context.

## What it catches

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Floating-point rounding makes repeated unit conversion drift.
- US customary and imperial gallons differ by about 20 percent.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift. US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
tosuk [note] quantity #1: dimensionless ratios still need a stated base to compare
tosuk [pass] quantity #2: the abbreviation m can mean metre or minute depending on con
tosuk [note] quantity #3: kB means 1000 bytes and KiB means 1024, and tools mix them f
tosuk [note] quantity #4: floating-point rounding makes repeated unit conversion drift
tosuk [note] quantity #5: US customary and imperial gallons differ by about 20 percent
tosuk [repair] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
tosuk [note] quantity #7: dimensionless ratios still need a stated base to compare
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
