# tegus

tegus checks email addresses and headers for outbox sweep problems and prints a short, stable report you can diff in CI.

tegus - outbox sweep for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/kot/releases) and [wiki](https://github.com/fehoz/kot/wiki)

## Motivation

Background. Plus addressing (user+tag) is supported by many providers but not all. On top of that, internationalized addresses need SMTPUTF8 support end to end.

## Running it

```sh
python -m tegus sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Header lines must be folded under 998 characters.
- A valid syntax says nothing about whether the mailbox exists.
- Display names with commas must be quoted.
- The local part is case-sensitive by spec but almost never in practice.

## Getting it

```sh
pip install git+https://github.com/fehoz/kot
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed addresss are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Plus addressing (user+tag) is supported by many providers but not all. Internationalized addresses need SMTPUTF8 support end to end. Header lines must be folded under 998 characters. A valid syntax says nothing about whether the mailbox exists. Display names with commas must be quoted. The local part is case-sensitive by spec but almost never in practice.

## Sample output

```
tegus [repair] address #1: plus addressing (user+tag) is supported by many providers bu
tegus [repair] address #2: internationalized addresses need SMTPUTF8 support end to end
tegus [pass] address #3: header lines must be folded under 998 characters
tegus [note] address #4: a valid syntax says nothing about whether the mailbox exists
tegus [pass] address #5: display names with commas must be quoted
tegus [repair] address #6: the local part is case-sensitive by spec but almost never in
tegus [repair] address #7: plus addressing (user+tag) is supported by many providers bu
tegus [repair] address #8: internationalized addresses need SMTPUTF8 support end to end
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

tegus only handles outbox sweep for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
