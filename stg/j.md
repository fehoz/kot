# lozim

I wrote lozim after the third time opaque checkup in URLs broke a release; it is one Python file.

lozim - opaque checkup for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/kot/releases) and [wiki](https://github.com/fehoz/kot/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/kot
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m lozim sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N URLs |
| `-` | read from stdin |

## Motivation

Background. Default ports (80, 443) are usually dropped in canonical form. On top of that, percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## What it catches

- A path of /a/../b normalizes to /b, which some proxies skip.
- Internationalized domain names are compared in punycode form.
- Query parameter order is not significant to most servers but breaks naive caching.

## Questions

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Default ports (80, 443) are usually dropped in canonical form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. A path of /a/../b normalizes to /b, which some proxies skip. Internationalized domain names are compared in punycode form. Query parameter order is not significant to most servers but breaks naive caching. The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Sample output

```
lozim [pass] URL #1: default ports (80, 443) are usually dropped in canonical for
lozim [note] URL #2: percent-encoding is case-insensitive in hex digits but many 
lozim [note] URL #3: a path of /a/../b normalizes to /b, which some proxies skip
lozim [repair] URL #4: internationalized domain names are compared in punycode form
lozim [repair] URL #5: query parameter order is not significant to most servers but
lozim [note] URL #6: the WHATWG URL standard and RFC 3986 parse some inputs diffe
lozim [pass] URL #7: default ports (80, 443) are usually dropped in canonical for
lozim [note] URL #8: percent-encoding is case-insensitive in hex digits but many 
lozim [repair] URL #9: a path of /a/../b normalizes to /b, which some proxies skip
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
