# fojaq

fojaq is a Python utility that inspects geographic coordinates for projection sanity issues and returns a precise exit code.

fojaq - projection sanity for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/kegu/releases) and [wiki](https://github.com/gomyx/kegu/wiki)

## Motivation

The short version: GeoJSON puts longitude before latitude, the reverse of most maps. Also, distance on a sphere is not Euclidean; haversine is the usual approximation.

## Getting it

```sh
pip install git+https://github.com/gomyx/kegu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m fojaq sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N points |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Degrees-minutes-seconds strings use several symbol conventions.
- Ring winding order matters in GeoJSON RFC 7946.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Malformed points are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

GeoJSON puts longitude before latitude, the reverse of most maps. Distance on a sphere is not Euclidean; haversine is the usual approximation. WGS84 and web mercator coordinates look alike but are not interchangeable. Degrees-minutes-seconds strings use several symbol conventions. Ring winding order matters in GeoJSON RFC 7946. Polygons that cross the antimeridian need special handling.

## Sample output

```
fojaq [note] point #1: GeoJSON puts longitude before latitude, the reverse of most 
fojaq [pass] point #2: distance on a sphere is not Euclidean; haversine is the usua
fojaq [note] point #3: WGS84 and web mercator coordinates look alike but are not in
fojaq [pass] point #4: degrees-minutes-seconds strings use several symbol conventio
fojaq [repair] point #5: ring winding order matters in GeoJSON RFC 7946
fojaq [note] point #6: polygons that cross the antimeridian need special handling
fojaq [repair] point #7: GeoJSON puts longitude before latitude, the reverse of most 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
