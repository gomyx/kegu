# xopes

xopes checks TLS certificates for ski layout problems and prints a short, stable report you can diff in CI.

xopes - ski layout for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/kegu/releases) and [wiki](https://github.com/gomyx/kegu/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/kegu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m xopes sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: clock skew on a client makes a fresh certificate look not-yet-valid. Also, wildcards cover exactly one label, not sub-subdomains.

## What it catches

- The subject CN is ignored by modern clients when a SAN extension is present.
- Intermediate certificates must be sent by the server; clients rarely fetch them.
- PEM bundles can hold certificates in any order, but servers expect leaf first.

## Questions

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

Clock skew on a client makes a fresh certificate look not-yet-valid. Wildcards cover exactly one label, not sub-subdomains. The subject CN is ignored by modern clients when a SAN extension is present. Intermediate certificates must be sent by the server; clients rarely fetch them. PEM bundles can hold certificates in any order, but servers expect leaf first. Public certificate lifetimes are capped and keep getting shorter.

## Sample output

```
xopes [pass] certificate #1: clock skew on a client makes a fresh certificate look not-ye
xopes [pass] certificate #2: wildcards cover exactly one label, not sub-subdomains
xopes [repair] certificate #3: the subject CN is ignored by modern clients when a SAN exten
xopes [repair] certificate #4: intermediate certificates must be sent by the server; client
xopes [repair] certificate #5: PEM bundles can hold certificates in any order, but servers 
xopes [repair] certificate #6: public certificate lifetimes are capped and keep getting sho
xopes [repair] certificate #7: clock skew on a client makes a fresh certificate look not-ye
xopes [note] certificate #8: wildcards cover exactly one label, not sub-subdomains
xopes [repair] certificate #9: the subject CN is ignored by modern clients when a SAN exten
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
