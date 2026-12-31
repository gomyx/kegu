# dijup

dijup checks version strings for spaces catalog problems and prints a short, stable report you can diff in CI.

dijup - spaces catalog for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/kegu/releases) and [wiki](https://github.com/gomyx/kegu/wiki)

## Getting it

```sh
npm install github:gomyx/kegu
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx dijup sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N versions |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

It is easy to assume this is solved. It is not: numeric pre-release identifiers compare numerically, others lexically, while caret ranges treat 0.x versions differently from 1.x and above.

## What it catches

- A leading v is common in tags but not part of the semver grammar.
- Leading zeros in numeric fields are invalid.
- Pre-release versions sort before the release with the same core version.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar. Leading zeros in numeric fields are invalid. Pre-release versions sort before the release with the same core version. Build metadata after + is ignored for precedence.

## Sample output

```
dijup [pass] version #1: numeric pre-release identifiers compare numerically, others 
dijup [pass] version #2: caret ranges treat 0.x versions differently from 1.x and abo
dijup [repair] version #3: a leading v is common in tags but not part of the semver gra
dijup [repair] version #4: leading zeros in numeric fields are invalid
dijup [pass] version #5: pre-release versions sort before the release with the same c
dijup [pass] version #6: build metadata after + is ignored for precedence
dijup [repair] version #7: numeric pre-release identifiers compare numerically, others 
dijup [repair] version #8: caret ranges treat 0.x versions differently from 1.x and abo
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
