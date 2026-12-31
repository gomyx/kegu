# kusuf

kusuf exists because candidate assay on version strings kept going wrong in our scripts.

kusuf - candidate assay for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/kegu/releases) and [wiki](https://github.com/gomyx/kegu/wiki)

## Motivation

The short version: numeric pre-release identifiers compare numerically, others lexically. Also, build metadata after + is ignored for precedence.

## Running it

```sh
npx kusuf sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Pre-release versions sort before the release with the same core version.
- Leading zeros in numeric fields are invalid.
- Caret ranges treat 0.x versions differently from 1.x and above.
- A leading v is common in tags but not part of the semver grammar.

## Getting it

```sh
npm install github:gomyx/kegu
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N versions |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence. Pre-release versions sort before the release with the same core version. Leading zeros in numeric fields are invalid. Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
kusuf [note] version #1: numeric pre-release identifiers compare numerically, others 
kusuf [note] version #2: build metadata after + is ignored for precedence
kusuf [pass] version #3: pre-release versions sort before the release with the same c
kusuf [repair] version #4: leading zeros in numeric fields are invalid
kusuf [repair] version #5: caret ranges treat 0.x versions differently from 1.x and abo
kusuf [repair] version #6: a leading v is common in tags but not part of the semver gra
kusuf [repair] version #7: numeric pre-release identifiers compare numerically, others 
kusuf [note] version #8: build metadata after + is ignored for precedence
kusuf [note] version #9: pre-release versions sort before the release with the same c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

kusuf only handles candidate assay for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
