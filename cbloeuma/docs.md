# fawif

fawif is a Python utility that inspects URLs for semicolons coverage issues and returns a precise exit code.

fawif - semicolons coverage for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/kegu/releases) and [wiki](https://github.com/gomyx/kegu/wiki)

## Motivation

Background. The WHATWG URL standard and RFC 3986 parse some inputs differently. On top of that, query parameter order is not significant to most servers but breaks naive caching.

## Running it

```sh
python -m fawif sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A path of /a/../b normalizes to /b, which some proxies skip.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- Default ports (80, 443) are usually dropped in canonical form.
- Internationalized domain names are compared in punycode form.

## Getting it

```sh
pip install git+https://github.com/gomyx/kegu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

The WHATWG URL standard and RFC 3986 parse some inputs differently. Query parameter order is not significant to most servers but breaks naive caching. A path of /a/../b normalizes to /b, which some proxies skip. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Default ports (80, 443) are usually dropped in canonical form. Internationalized domain names are compared in punycode form.

## Sample output

```
fawif [repair] URL #1: the WHATWG URL standard and RFC 3986 parse some inputs diffe
fawif [repair] URL #2: query parameter order is not significant to most servers but
fawif [repair] URL #3: a path of /a/../b normalizes to /b, which some proxies skip
fawif [pass] URL #4: percent-encoding is case-insensitive in hex digits but many 
fawif [note] URL #5: default ports (80, 443) are usually dropped in canonical for
fawif [pass] URL #6: internationalized domain names are compared in punycode form
fawif [pass] URL #7: the WHATWG URL standard and RFC 3986 parse some inputs diffe
fawif [note] URL #8: query parameter order is not significant to most servers but
fawif [repair] URL #9: a path of /a/../b normalizes to /b, which some proxies skip
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

fawif only handles semicolons coverage for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
