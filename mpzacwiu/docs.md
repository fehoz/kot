# xokis

I wrote xokis after the third time quart recap in measured quantities broke a release; it is one TypeScript file.

xokis - quart recap for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/kot/releases) and [wiki](https://github.com/fehoz/kot/wiki)

## Motivation

The short version: dimensionless ratios still need a stated base to compare. Also, floating-point rounding makes repeated unit conversion drift.

## Running it

```sh
npx xokis sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- The abbreviation m can mean metre or minute depending on context.
- US customary and imperial gallons differ by about 20 percent.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Getting it

```sh
npm install github:fehoz/kot
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift. KB means 1000 bytes and KiB means 1024, and tools mix them freely. The abbreviation m can mean metre or minute depending on context. US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
xokis [pass] quantity #1: dimensionless ratios still need a stated base to compare
xokis [pass] quantity #2: floating-point rounding makes repeated unit conversion drift
xokis [pass] quantity #3: kB means 1000 bytes and KiB means 1024, and tools mix them f
xokis [note] quantity #4: the abbreviation m can mean metre or minute depending on con
xokis [pass] quantity #5: US customary and imperial gallons differ by about 20 percent
xokis [note] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
xokis [note] quantity #7: dimensionless ratios still need a stated base to compare
xokis [note] quantity #8: floating-point rounding makes repeated unit conversion drift
xokis [repair] quantity #9: kB means 1000 bytes and KiB means 1024, and tools mix them f
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

xokis only handles quart recap for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
