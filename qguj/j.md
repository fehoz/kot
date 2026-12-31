# gaven

I wrote gaven after the third time dnsbl outline in email addresses and headers broke a release; it is one Python file.

gaven - dnsbl outline for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/kot/releases) and [wiki](https://github.com/fehoz/kot/wiki)

## Running it

```sh
python -m gaven sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: internationalized addresses need SMTPUTF8 support end to end, while display names with commas must be quoted.

## Getting it

```sh
pip install git+https://github.com/fehoz/kot
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Header lines must be folded under 998 characters.
- A valid syntax says nothing about whether the mailbox exists.
- The local part is case-sensitive by spec but almost never in practice.
- Plus addressing (user+tag) is supported by many providers but not all.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N addresss |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

Internationalized addresses need SMTPUTF8 support end to end. Display names with commas must be quoted. Header lines must be folded under 998 characters. A valid syntax says nothing about whether the mailbox exists. The local part is case-sensitive by spec but almost never in practice. Plus addressing (user+tag) is supported by many providers but not all.

## Sample output

```
gaven [repair] address #1: internationalized addresses need SMTPUTF8 support end to end
gaven [pass] address #2: display names with commas must be quoted
gaven [note] address #3: header lines must be folded under 998 characters
gaven [note] address #4: a valid syntax says nothing about whether the mailbox exists
gaven [repair] address #5: the local part is case-sensitive by spec but almost never in
gaven [pass] address #6: plus addressing (user+tag) is supported by many providers bu
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

gaven only handles dnsbl outline for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
