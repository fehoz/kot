# gorej

gorej exists because rhumb breakdown on geographic coordinates kept going wrong in our scripts.

gorej - rhumb breakdown for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/kot/releases) and [wiki](https://github.com/fehoz/kot/wiki)

## Motivation

The short version: polygons that cross the antimeridian need special handling. Also, degrees-minutes-seconds strings use several symbol conventions.

## Running it

```sh
python -m gorej sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Ring winding order matters in GeoJSON RFC 7946.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- WGS84 and web mercator coordinates look alike but are not interchangeable.

## Getting it

```sh
pip install git+https://github.com/fehoz/kot
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N points |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed points are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Polygons that cross the antimeridian need special handling. Degrees-minutes-seconds strings use several symbol conventions. Ring winding order matters in GeoJSON RFC 7946. GeoJSON puts longitude before latitude, the reverse of most maps. WGS84 and web mercator coordinates look alike but are not interchangeable. Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Sample output

```
gorej [note] point #1: polygons that cross the antimeridian need special handling
gorej [repair] point #2: degrees-minutes-seconds strings use several symbol conventio
gorej [repair] point #3: ring winding order matters in GeoJSON RFC 7946
gorej [repair] point #4: GeoJSON puts longitude before latitude, the reverse of most 
gorej [pass] point #5: WGS84 and web mercator coordinates look alike but are not in
gorej [repair] point #6: distance on a sphere is not Euclidean; haversine is the usua
gorej [pass] point #7: polygons that cross the antimeridian need special handling
gorej [repair] point #8: degrees-minutes-seconds strings use several symbol conventio
gorej [repair] point #9: ring winding order matters in GeoJSON RFC 7946
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

gorej only handles rhumb breakdown for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
