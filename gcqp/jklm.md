# zikit

I wrote zikit after the third time stopsignal survey in Dockerfiles broke a release; it is one Python file.

zikit - stopsignal survey for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/kegu/releases) and [wiki](https://github.com/gomyx/kegu/wiki)

## Motivation

Background. The latest tag is mutable and breaks reproducible builds. On top of that, shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Running it

```sh
python -m zikit sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- ADD auto-extracts local tar archives while COPY does not.
- A .dockerignore file controls what reaches the build context.
- Build arguments declared before FROM are only visible to FROM lines.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Getting it

```sh
pip install git+https://github.com/gomyx/kegu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N instructions |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

The latest tag is mutable and breaks reproducible builds. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. ADD auto-extracts local tar archives while COPY does not. A .dockerignore file controls what reaches the build context. Build arguments declared before FROM are only visible to FROM lines. Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Sample output

```
zikit [note] instruction #1: the latest tag is mutable and breaks reproducible builds
zikit [pass] instruction #2: shell-form CMD runs under /bin/sh -c and does not receive si
zikit [pass] instruction #3: ADD auto-extracts local tar archives while COPY does not
zikit [pass] instruction #4: a .dockerignore file controls what reaches the build context
zikit [pass] instruction #5: build arguments declared before FROM are only visible to FRO
zikit [note] instruction #6: each RUN line creates a layer, so cleanup in a later line do
zikit [repair] instruction #7: the latest tag is mutable and breaks reproducible builds
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

zikit only handles stopsignal survey for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
