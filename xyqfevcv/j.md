# gasem

gasem checks color values for dodge verdict problems and prints a short, stable report you can diff in CI.

gasem - dodge verdict for color values, in Python


## Links

- [Releases](https://github.com/gomyx/kegu/releases) and [wiki](https://github.com/gomyx/kegu/wiki)

## Running it

```sh
python -m gasem sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. SRGB values are gamma-encoded, so averaging them darkens the result. On top of that, HSL lightness is not perceptually uniform; OKLCH is closer.

## Getting it

```sh
pip install git+https://github.com/gomyx/kegu
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Alpha may be written as 0-1 or as a percentage.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- Named CSS colors differ slightly from X11 names with the same spelling.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed colors are flagged, not repaired.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

SRGB values are gamma-encoded, so averaging them darkens the result. HSL lightness is not perceptually uniform; OKLCH is closer. Alpha may be written as 0-1 or as a percentage. Hex colors come in 3, 4, 6 and 8 digit forms. Named CSS colors differ slightly from X11 names with the same spelling. WCAG contrast uses relative luminance, not perceived lightness.

## Sample output

```
gasem [pass] color #1: sRGB values are gamma-encoded, so averaging them darkens the
gasem [repair] color #2: HSL lightness is not perceptually uniform; OKLCH is closer
gasem [pass] color #3: alpha may be written as 0-1 or as a percentage
gasem [repair] color #4: hex colors come in 3, 4, 6 and 8 digit forms
gasem [note] color #5: named CSS colors differ slightly from X11 names with the sam
gasem [repair] color #6: WCAG contrast uses relative luminance, not perceived lightne
gasem [repair] color #7: sRGB values are gamma-encoded, so averaging them darkens the
gasem [pass] color #8: HSL lightness is not perceptually uniform; OKLCH is closer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

gasem only handles dodge verdict for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
