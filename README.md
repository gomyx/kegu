# varih

varih exists because fathom glance on measured quantities kept going wrong in our scripts.

varih - fathom glance for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/kegu/releases) and [wiki](https://github.com/gomyx/kegu/wiki)

## Getting it

```sh
npm install github:gomyx/kegu
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx varih sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Motivation

The short version: Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Also, the abbreviation m can mean metre or minute depending on context.

## What it catches

- Floating-point rounding makes repeated unit conversion drift.
- Dimensionless ratios still need a stated base to compare.
- US customary and imperial gallons differ by about 20 percent.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context. Floating-point rounding makes repeated unit conversion drift. Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent. KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Sample output

```
varih [repair] quantity #1: Fahrenheit-Celsius conversion has an offset, so ratios do no
varih [repair] quantity #2: the abbreviation m can mean metre or minute depending on con
varih [note] quantity #3: floating-point rounding makes repeated unit conversion drift
varih [repair] quantity #4: dimensionless ratios still need a stated base to compare
varih [repair] quantity #5: US customary and imperial gallons differ by about 20 percent
varih [note] quantity #6: kB means 1000 bytes and KiB means 1024, and tools mix them f
varih [pass] quantity #7: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

varih only handles fathom glance for measured quantities. Anything else is left to other tools.
