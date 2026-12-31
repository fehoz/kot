# walef

I wrote walef after the third time cargo catalog in TOML files broke a release; it is one Python file.

walef - cargo catalog for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/kot/releases) and [wiki](https://github.com/fehoz/kot/wiki)

## Motivation

Background. Dotted keys and table headers can define the same table in conflicting ways. On top of that, inline tables cannot span multiple lines in TOML 1.0.

## Getting it

```sh
pip install git+https://github.com/fehoz/kot
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m walef sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N tables |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## What it catches

- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Integers are 64-bit, so larger values must be strings.
- Local date-times carry no offset and are easy to misread as UTC.

## Questions

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Dotted keys and table headers can define the same table in conflicting ways. Inline tables cannot span multiple lines in TOML 1.0. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Integers are 64-bit, so larger values must be strings. Local date-times carry no offset and are easy to misread as UTC. A table cannot be defined twice, even with the same keys.

## Sample output

```
walef [note] table #1: dotted keys and table headers can define the same table in c
walef [note] table #2: inline tables cannot span multiple lines in TOML 1.0
walef [note] table #3: arrays of tables ([[x]]) and plain arrays look similar but b
walef [pass] table #4: integers are 64-bit, so larger values must be strings
walef [pass] table #5: local date-times carry no offset and are easy to misread as 
walef [pass] table #6: a table cannot be defined twice, even with the same keys
walef [note] table #7: dotted keys and table headers can define the same table in c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

walef only handles cargo catalog for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
