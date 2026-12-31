# kogub

I wrote kogub after the third time heartbleed catalog in TLS certificates broke a release; it is one Python file.

kogub - heartbleed catalog for TLS certificates, in Python


## Links

- [Releases](https://github.com/fehoz/kot/releases) and [wiki](https://github.com/fehoz/kot/wiki)

## Motivation

Background. The subject CN is ignored by modern clients when a SAN extension is present. On top of that, intermediate certificates must be sent by the server; clients rarely fetch them.

## Running it

```sh
python -m kogub sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Wildcards cover exactly one label, not sub-subdomains.
- Clock skew on a client makes a fresh certificate look not-yet-valid.
- Public certificate lifetimes are capped and keep getting shorter.
- PEM bundles can hold certificates in any order, but servers expect leaf first.

## Getting it

```sh
pip install git+https://github.com/fehoz/kot
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N certificates |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

The subject CN is ignored by modern clients when a SAN extension is present. Intermediate certificates must be sent by the server; clients rarely fetch them. Wildcards cover exactly one label, not sub-subdomains. Clock skew on a client makes a fresh certificate look not-yet-valid. Public certificate lifetimes are capped and keep getting shorter. PEM bundles can hold certificates in any order, but servers expect leaf first.

## Sample output

```
kogub [pass] certificate #1: the subject CN is ignored by modern clients when a SAN exten
kogub [repair] certificate #2: intermediate certificates must be sent by the server; client
kogub [repair] certificate #3: wildcards cover exactly one label, not sub-subdomains
kogub [note] certificate #4: clock skew on a client makes a fresh certificate look not-ye
kogub [repair] certificate #5: public certificate lifetimes are capped and keep getting sho
kogub [note] certificate #6: PEM bundles can hold certificates in any order, but servers 
kogub [repair] certificate #7: the subject CN is ignored by modern clients when a SAN exten
kogub [pass] certificate #8: intermediate certificates must be sent by the server; client
kogub [note] certificate #9: wildcards cover exactly one label, not sub-subdomains
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
