# kixir

I wrote kixir after the third time subdomain findings in DNS records broke a release; it is one TypeScript file.

kixir - subdomain findings for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/kegu/releases) and [wiki](https://github.com/gomyx/kegu/wiki)

## Running it

```sh
npx kixir sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. On top of that, a CNAME cannot coexist with other records at the same name.

## Getting it

```sh
npm install github:gomyx/kegu
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- TXT records longer than 255 bytes are split into several strings.
- Wildcard records do not match names that exist with other types.
- Trailing dots make a name absolute; without one it may be completed with a search domain.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N records |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Malformed records are flagged, not repaired.

## Questions

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. A CNAME cannot coexist with other records at the same name. TXT records longer than 255 bytes are split into several strings. Wildcard records do not match names that exist with other types. Trailing dots make a name absolute; without one it may be completed with a search domain. SPF allows at most 10 DNS lookups during evaluation.

## Sample output

```
kixir [note] record #1: TTLs are cached by resolvers, so lowering one takes effect o
kixir [repair] record #2: a CNAME cannot coexist with other records at the same name
kixir [repair] record #3: TXT records longer than 255 bytes are split into several str
kixir [pass] record #4: wildcard records do not match names that exist with other ty
kixir [pass] record #5: trailing dots make a name absolute; without one it may be co
kixir [note] record #6: SPF allows at most 10 DNS lookups during evaluation
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
