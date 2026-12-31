# faxah

faxah is a Python utility that inspects Dockerfiles for tty roster issues and returns a precise exit code.

faxah - tty roster for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/kegu/releases) and [wiki](https://github.com/gomyx/kegu/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/kegu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m faxah sample.docker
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
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N instructions |
| `--fail-fast` | stop at the first finding |

## Motivation

The short version: ADD auto-extracts local tar archives while COPY does not. Also, build arguments declared before FROM are only visible to FROM lines.

## What it catches

- A .dockerignore file controls what reaches the build context.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- The latest tag is mutable and breaks reproducible builds.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

ADD auto-extracts local tar archives while COPY does not. Build arguments declared before FROM are only visible to FROM lines. A .dockerignore file controls what reaches the build context. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds. Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Sample output

```
faxah [note] instruction #1: ADD auto-extracts local tar archives while COPY does not
faxah [repair] instruction #2: build arguments declared before FROM are only visible to FRO
faxah [pass] instruction #3: a .dockerignore file controls what reaches the build context
faxah [repair] instruction #4: shell-form CMD runs under /bin/sh -c and does not receive si
faxah [pass] instruction #5: the latest tag is mutable and breaks reproducible builds
faxah [repair] instruction #6: each RUN line creates a layer, so cleanup in a later line do
faxah [note] instruction #7: ADD auto-extracts local tar archives while COPY does not
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
