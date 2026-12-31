# kurol

kurol is a Python utility that inspects color values for rrggbb tally issues and returns a precise exit code.

kurol - rrggbb tally for color values, in Python


## Links

- [Releases](https://github.com/gomyx/kegu/releases) and [wiki](https://github.com/gomyx/kegu/wiki)

## Motivation

It is easy to assume this is solved. It is not: sRGB values are gamma-encoded, so averaging them darkens the result, while HSL lightness is not perceptually uniform; OKLCH is closer.

## Running it

```sh
python -m kurol sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- WCAG contrast uses relative luminance, not perceived lightness.
- Alpha may be written as 0-1 or as a percentage.
- Named CSS colors differ slightly from X11 names with the same spelling.

## Getting it

```sh
pip install git+https://github.com/gomyx/kegu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--limit N` | inspect at most N colors |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

SRGB values are gamma-encoded, so averaging them darkens the result. HSL lightness is not perceptually uniform; OKLCH is closer. WCAG contrast uses relative luminance, not perceived lightness. Alpha may be written as 0-1 or as a percentage. Named CSS colors differ slightly from X11 names with the same spelling. Hex colors come in 3, 4, 6 and 8 digit forms.

## Sample output

```
kurol [repair] color #1: sRGB values are gamma-encoded, so averaging them darkens the
kurol [pass] color #2: HSL lightness is not perceptually uniform; OKLCH is closer
kurol [repair] color #3: WCAG contrast uses relative luminance, not perceived lightne
kurol [note] color #4: alpha may be written as 0-1 or as a percentage
kurol [note] color #5: named CSS colors differ slightly from X11 names with the sam
kurol [repair] color #6: hex colors come in 3, 4, 6 and 8 digit forms
kurol [pass] color #7: sRGB values are gamma-encoded, so averaging them darkens the
kurol [repair] color #8: HSL lightness is not perceptually uniform; OKLCH is closer
kurol [note] color #9: WCAG contrast uses relative luminance, not perceived lightne
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

kurol only handles rrggbb tally for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
