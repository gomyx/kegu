# cexow

I wrote cexow after the third time iidfile glance in Dockerfiles broke a release; it is one Python file.

cexow - iidfile glance for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/kegu/releases) and [wiki](https://github.com/gomyx/kegu/wiki)

## Motivation

Background. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. On top of that, build arguments declared before FROM are only visible to FROM lines.

## Getting it

```sh
pip install git+https://github.com/gomyx/kegu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m cexow sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## What it catches

- A .dockerignore file controls what reaches the build context.
- ADD auto-extracts local tar archives while COPY does not.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- The latest tag is mutable and breaks reproducible builds.

## Questions

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Build arguments declared before FROM are only visible to FROM lines. A .dockerignore file controls what reaches the build context. ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. The latest tag is mutable and breaks reproducible builds.

## Sample output

```
cexow [repair] instruction #1: shell-form CMD runs under /bin/sh -c and does not receive si
cexow [note] instruction #2: build arguments declared before FROM are only visible to FRO
cexow [note] instruction #3: a .dockerignore file controls what reaches the build context
cexow [pass] instruction #4: ADD auto-extracts local tar archives while COPY does not
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

cexow only handles iidfile glance for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
