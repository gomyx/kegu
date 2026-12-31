# xofog

xofog is a TypeScript utility that inspects YAML documents for camel grade issues and returns a precise exit code.

xofog - camel grade for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/kegu/releases) and [wiki](https://github.com/gomyx/kegu/wiki)

## Motivation

Background. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. On top of that, a document can hold several streams separated by ---.

## Getting it

```sh
npm install github:gomyx/kegu
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx xofog sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N documents |

## What it catches

- Tabs are not allowed for indentation, only spaces.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Malformed documents are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. A document can hold several streams separated by ---. Tabs are not allowed for indentation, only spaces. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Anchors and aliases can expand exponentially (the billion laughs pattern).

## Sample output

```
xofog [note] document #1: the Norway problem: unquoted NO, off and y become booleans u
xofog [pass] document #2: a document can hold several streams separated by ---
xofog [repair] document #3: tabs are not allowed for indentation, only spaces
xofog [repair] document #4: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

xofog only handles camel grade for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
