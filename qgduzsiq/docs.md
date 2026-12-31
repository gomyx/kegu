# naxox

I wrote naxox after the third time milestone metrics in version strings broke a release; it is one TypeScript file.

naxox - milestone metrics for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/kegu/releases) and [wiki](https://github.com/gomyx/kegu/wiki)

## Motivation

The short version: build metadata after + is ignored for precedence. Also, caret ranges treat 0.x versions differently from 1.x and above.

## Getting it

```sh
npm install github:gomyx/kegu
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx naxox sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N versions |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- A leading v is common in tags but not part of the semver grammar.
- Pre-release versions sort before the release with the same core version.
- Leading zeros in numeric fields are invalid.
- Numeric pre-release identifiers compare numerically, others lexically.

## Questions

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Build metadata after + is ignored for precedence. Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar. Pre-release versions sort before the release with the same core version. Leading zeros in numeric fields are invalid. Numeric pre-release identifiers compare numerically, others lexically.

## Sample output

```
naxox [note] version #1: build metadata after + is ignored for precedence
naxox [note] version #2: caret ranges treat 0.x versions differently from 1.x and abo
naxox [note] version #3: a leading v is common in tags but not part of the semver gra
naxox [repair] version #4: pre-release versions sort before the release with the same c
naxox [repair] version #5: leading zeros in numeric fields are invalid
naxox [note] version #6: numeric pre-release identifiers compare numerically, others 
naxox [repair] version #7: build metadata after + is ignored for precedence
naxox [note] version #8: caret ranges treat 0.x versions differently from 1.x and abo
naxox [note] version #9: a leading v is common in tags but not part of the semver gra
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
