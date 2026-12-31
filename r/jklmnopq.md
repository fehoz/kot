# jeven

jeven exists because image triage on Dockerfiles kept going wrong in our scripts.

jeven - image triage for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/kot/releases) and [wiki](https://github.com/fehoz/kot/wiki)

## Motivation

Background. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. On top of that, ADD auto-extracts local tar archives while COPY does not.

## Running it

```sh
python -m jeven sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The latest tag is mutable and breaks reproducible builds.
- Build arguments declared before FROM are only visible to FROM lines.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- A .dockerignore file controls what reaches the build context.

## Getting it

```sh
pip install git+https://github.com/fehoz/kot
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N instructions |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

Each RUN line creates a layer, so cleanup in a later line does not shrink the image. ADD auto-extracts local tar archives while COPY does not. The latest tag is mutable and breaks reproducible builds. Build arguments declared before FROM are only visible to FROM lines. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. A .dockerignore file controls what reaches the build context.

## Sample output

```
jeven [repair] instruction #1: each RUN line creates a layer, so cleanup in a later line do
jeven [pass] instruction #2: ADD auto-extracts local tar archives while COPY does not
jeven [note] instruction #3: the latest tag is mutable and breaks reproducible builds
jeven [repair] instruction #4: build arguments declared before FROM are only visible to FRO
jeven [repair] instruction #5: shell-form CMD runs under /bin/sh -c and does not receive si
jeven [note] instruction #6: a .dockerignore file controls what reaches the build context
jeven [repair] instruction #7: each RUN line creates a layer, so cleanup in a later line do
jeven [pass] instruction #8: ADD auto-extracts local tar archives while COPY does not
jeven [pass] instruction #9: the latest tag is mutable and breaks reproducible builds
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
