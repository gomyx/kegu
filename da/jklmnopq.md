# sezef

sezef checks YAML documents for camel measure problems and prints a short, stable report you can diff in CI.

sezef - camel measure for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/kegu/releases) and [wiki](https://github.com/gomyx/kegu/wiki)

## Motivation

It is easy to assume this is solved. It is not: merge keys (<<) are a 1.1 extension that some 1.2 parsers drop, while anchors and aliases can expand exponentially (the billion laughs pattern).

## Running it

```sh
npx sezef sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A document can hold several streams separated by ---.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Getting it

```sh
npm install github:gomyx/kegu
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Anchors and aliases can expand exponentially (the billion laughs pattern). A document can hold several streams separated by ---. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Tabs are not allowed for indentation, only spaces.

## Sample output

```
sezef [note] document #1: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
sezef [repair] document #2: anchors and aliases can expand exponentially (the billion la
sezef [repair] document #3: a document can hold several streams separated by ---
sezef [note] document #4: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
sezef [repair] document #5: the Norway problem: unquoted NO, off and y become booleans u
sezef [note] document #6: tabs are not allowed for indentation, only spaces
sezef [note] document #7: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
sezef [note] document #8: anchors and aliases can expand exponentially (the billion la
sezef [repair] document #9: a document can hold several streams separated by ---
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

sezef only handles camel measure for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
