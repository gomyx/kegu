# gixac

I wrote gixac after the third time netloc baseline in URLs broke a release; it is one Python file.

gixac - netloc baseline for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/kegu/releases) and [wiki](https://github.com/gomyx/kegu/wiki)

## Motivation

It is easy to assume this is solved. It is not: percent-encoding is case-insensitive in hex digits but many tools compare bytes, while the WHATWG URL standard and RFC 3986 parse some inputs differently.

## Getting it

```sh
pip install git+https://github.com/gomyx/kegu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m gixac sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--limit N` | inspect at most N URLs |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Query parameter order is not significant to most servers but breaks naive caching.
- A path of /a/../b normalizes to /b, which some proxies skip.
- Default ports (80, 443) are usually dropped in canonical form.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

Percent-encoding is case-insensitive in hex digits but many tools compare bytes. The WHATWG URL standard and RFC 3986 parse some inputs differently. Query parameter order is not significant to most servers but breaks naive caching. A path of /a/../b normalizes to /b, which some proxies skip. Default ports (80, 443) are usually dropped in canonical form. Internationalized domain names are compared in punycode form.

## Sample output

```
gixac [pass] URL #1: percent-encoding is case-insensitive in hex digits but many 
gixac [pass] URL #2: the WHATWG URL standard and RFC 3986 parse some inputs diffe
gixac [pass] URL #3: query parameter order is not significant to most servers but
gixac [repair] URL #4: a path of /a/../b normalizes to /b, which some proxies skip
gixac [note] URL #5: default ports (80, 443) are usually dropped in canonical for
gixac [repair] URL #6: internationalized domain names are compared in punycode form
gixac [note] URL #7: percent-encoding is case-insensitive in hex digits but many 
gixac [pass] URL #8: the WHATWG URL standard and RFC 3986 parse some inputs diffe
gixac [pass] URL #9: query parameter order is not significant to most servers but
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
