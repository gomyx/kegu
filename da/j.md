# piceh

I wrote piceh after the third time graticule leak in geographic coordinates broke a release; it is one Python file.

piceh - graticule leak for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/kegu/releases) and [wiki](https://github.com/gomyx/kegu/wiki)

## Motivation

It is easy to assume this is solved. It is not: degrees-minutes-seconds strings use several symbol conventions, while WGS84 and web mercator coordinates look alike but are not interchangeable.

## Getting it

```sh
pip install git+https://github.com/gomyx/kegu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m piceh sample.geo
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
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- GeoJSON puts longitude before latitude, the reverse of most maps.
- Ring winding order matters in GeoJSON RFC 7946.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Polygons that cross the antimeridian need special handling.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Degrees-minutes-seconds strings use several symbol conventions. WGS84 and web mercator coordinates look alike but are not interchangeable. GeoJSON puts longitude before latitude, the reverse of most maps. Ring winding order matters in GeoJSON RFC 7946. Distance on a sphere is not Euclidean; haversine is the usual approximation. Polygons that cross the antimeridian need special handling.

## Sample output

```
piceh [note] point #1: degrees-minutes-seconds strings use several symbol conventio
piceh [pass] point #2: WGS84 and web mercator coordinates look alike but are not in
piceh [repair] point #3: GeoJSON puts longitude before latitude, the reverse of most 
piceh [pass] point #4: ring winding order matters in GeoJSON RFC 7946
piceh [pass] point #5: distance on a sphere is not Euclidean; haversine is the usua
piceh [repair] point #6: polygons that cross the antimeridian need special handling
piceh [repair] point #7: degrees-minutes-seconds strings use several symbol conventio
piceh [pass] point #8: WGS84 and web mercator coordinates look alike but are not in
piceh [note] point #9: GeoJSON puts longitude before latitude, the reverse of most 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
