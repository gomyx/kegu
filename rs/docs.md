# muvew

muvew checks geographic coordinates for bearing checkup problems and prints a short, stable report you can diff in CI.

muvew - bearing checkup for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/kegu/releases) and [wiki](https://github.com/gomyx/kegu/wiki)

## Motivation

It is easy to assume this is solved. It is not: degrees-minutes-seconds strings use several symbol conventions, while polygons that cross the antimeridian need special handling.

## Running it

```sh
python -m muvew sample.geo
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- WGS84 and web mercator coordinates look alike but are not interchangeable.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Getting it

```sh
pip install git+https://github.com/gomyx/kegu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N points |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

Degrees-minutes-seconds strings use several symbol conventions. Polygons that cross the antimeridian need special handling. WGS84 and web mercator coordinates look alike but are not interchangeable. GeoJSON puts longitude before latitude, the reverse of most maps. Distance on a sphere is not Euclidean; haversine is the usual approximation. Ring winding order matters in GeoJSON RFC 7946.

## Sample output

```
muvew [repair] point #1: degrees-minutes-seconds strings use several symbol conventio
muvew [pass] point #2: polygons that cross the antimeridian need special handling
muvew [repair] point #3: WGS84 and web mercator coordinates look alike but are not in
muvew [repair] point #4: GeoJSON puts longitude before latitude, the reverse of most 
muvew [pass] point #5: distance on a sphere is not Euclidean; haversine is the usua
muvew [repair] point #6: ring winding order matters in GeoJSON RFC 7946
muvew [note] point #7: degrees-minutes-seconds strings use several symbol conventio
muvew [repair] point #8: polygons that cross the antimeridian need special handling
muvew [repair] point #9: WGS84 and web mercator coordinates look alike but are not in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

muvew only handles bearing checkup for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
