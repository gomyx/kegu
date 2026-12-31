# vuquj

vuquj is a TypeScript utility that inspects version strings for malformed ranking issues and returns a precise exit code.

vuquj - malformed ranking for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/kegu/releases) and [wiki](https://github.com/gomyx/kegu/wiki)

## Motivation

Background. Pre-release versions sort before the release with the same core version. On top of that, leading zeros in numeric fields are invalid.

## Getting it

```sh
npm install github:gomyx/kegu
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx vuquj sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## What it catches

- Build metadata after + is ignored for precedence.
- A leading v is common in tags but not part of the semver grammar.
- Caret ranges treat 0.x versions differently from 1.x and above.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Pre-release versions sort before the release with the same core version. Leading zeros in numeric fields are invalid. Build metadata after + is ignored for precedence. A leading v is common in tags but not part of the semver grammar. Caret ranges treat 0.x versions differently from 1.x and above. Numeric pre-release identifiers compare numerically, others lexically.

## Sample output

```
vuquj [repair] version #1: pre-release versions sort before the release with the same c
vuquj [repair] version #2: leading zeros in numeric fields are invalid
vuquj [note] version #3: build metadata after + is ignored for precedence
vuquj [pass] version #4: a leading v is common in tags but not part of the semver gra
vuquj [note] version #5: caret ranges treat 0.x versions differently from 1.x and abo
vuquj [repair] version #6: numeric pre-release identifiers compare numerically, others 
vuquj [pass] version #7: pre-release versions sort before the release with the same c
vuquj [repair] version #8: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

vuquj only handles malformed ranking for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
