# junaj

junaj is a TypeScript utility that inspects DNS records for servfail hygiene issues and returns a precise exit code.

junaj - servfail hygiene for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/kot/releases) and [wiki](https://github.com/fehoz/kot/wiki)

## Motivation

Background. Wildcard records do not match names that exist with other types. On top of that, trailing dots make a name absolute; without one it may be completed with a search domain.

## Getting it

```sh
npm install github:fehoz/kot
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx junaj sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N records |

## What it catches

- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- A CNAME cannot coexist with other records at the same name.
- SPF allows at most 10 DNS lookups during evaluation.
- TXT records longer than 255 bytes are split into several strings.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

Wildcard records do not match names that exist with other types. Trailing dots make a name absolute; without one it may be completed with a search domain. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. A CNAME cannot coexist with other records at the same name. SPF allows at most 10 DNS lookups during evaluation. TXT records longer than 255 bytes are split into several strings.

## Sample output

```
junaj [note] record #1: wildcard records do not match names that exist with other ty
junaj [pass] record #2: trailing dots make a name absolute; without one it may be co
junaj [pass] record #3: TTLs are cached by resolvers, so lowering one takes effect o
junaj [note] record #4: a CNAME cannot coexist with other records at the same name
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
