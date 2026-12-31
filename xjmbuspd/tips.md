# wecew

I wrote wecew after the third time homoglyph leak in URLs broke a release; it is one Python file.

wecew - homoglyph leak for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/kot/releases) and [wiki](https://github.com/fehoz/kot/wiki)

## Motivation

The short version: the WHATWG URL standard and RFC 3986 parse some inputs differently. Also, a path of /a/../b normalizes to /b, which some proxies skip.

## Running it

```sh
python -m wecew sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Default ports (80, 443) are usually dropped in canonical form.
- Query parameter order is not significant to most servers but breaks naive caching.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Getting it

```sh
pip install git+https://github.com/fehoz/kot
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

The WHATWG URL standard and RFC 3986 parse some inputs differently. A path of /a/../b normalizes to /b, which some proxies skip. Default ports (80, 443) are usually dropped in canonical form. Query parameter order is not significant to most servers but breaks naive caching. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Internationalized domain names are compared in punycode form.

## Sample output

```
wecew [pass] URL #1: the WHATWG URL standard and RFC 3986 parse some inputs diffe
wecew [pass] URL #2: a path of /a/../b normalizes to /b, which some proxies skip
wecew [pass] URL #3: default ports (80, 443) are usually dropped in canonical for
wecew [note] URL #4: query parameter order is not significant to most servers but
wecew [repair] URL #5: percent-encoding is case-insensitive in hex digits but many 
wecew [repair] URL #6: internationalized domain names are compared in punycode form
wecew [pass] URL #7: the WHATWG URL standard and RFC 3986 parse some inputs diffe
wecew [note] URL #8: a path of /a/../b normalizes to /b, which some proxies skip
wecew [repair] URL #9: default ports (80, 443) are usually dropped in canonical for
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
