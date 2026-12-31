# gupow

gupow is a Python utility that inspects Dockerfiles for volumes lineage issues and returns a precise exit code.

gupow - volumes lineage for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/kegu/releases) and [wiki](https://github.com/gomyx/kegu/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/kegu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m gupow sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N instructions |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

The short version: the latest tag is mutable and breaks reproducible builds. Also, ADD auto-extracts local tar archives while COPY does not.

## What it catches

- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- A .dockerignore file controls what reaches the build context.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

The latest tag is mutable and breaks reproducible builds. ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. A .dockerignore file controls what reaches the build context. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Build arguments declared before FROM are only visible to FROM lines.

## Sample output

```
gupow [pass] instruction #1: the latest tag is mutable and breaks reproducible builds
gupow [repair] instruction #2: ADD auto-extracts local tar archives while COPY does not
gupow [note] instruction #3: each RUN line creates a layer, so cleanup in a later line do
gupow [repair] instruction #4: a .dockerignore file controls what reaches the build context
gupow [pass] instruction #5: shell-form CMD runs under /bin/sh -c and does not receive si
gupow [repair] instruction #6: build arguments declared before FROM are only visible to FRO
gupow [repair] instruction #7: the latest tag is mutable and breaks reproducible builds
gupow [pass] instruction #8: ADD auto-extracts local tar archives while COPY does not
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
