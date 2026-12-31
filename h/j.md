# carut

carut exists because keytag rollup on DNS records kept going wrong in our scripts.

carut - keytag rollup for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/kegu/releases) and [wiki](https://github.com/gomyx/kegu/wiki)

## Running it

```sh
npx carut sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: SPF allows at most 10 DNS lookups during evaluation. Also, trailing dots make a name absolute; without one it may be completed with a search domain.

## Getting it

```sh
npm install github:gomyx/kegu
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- TXT records longer than 255 bytes are split into several strings.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- A CNAME cannot coexist with other records at the same name.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--limit N` | inspect at most N records |

## Known gaps

Malformed records are flagged, not repaired.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

SPF allows at most 10 DNS lookups during evaluation. Trailing dots make a name absolute; without one it may be completed with a search domain. TXT records longer than 255 bytes are split into several strings. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. A CNAME cannot coexist with other records at the same name. Wildcard records do not match names that exist with other types.

## Sample output

```
carut [pass] record #1: SPF allows at most 10 DNS lookups during evaluation
carut [repair] record #2: trailing dots make a name absolute; without one it may be co
carut [pass] record #3: TXT records longer than 255 bytes are split into several str
carut [note] record #4: TTLs are cached by resolvers, so lowering one takes effect o
carut [pass] record #5: a CNAME cannot coexist with other records at the same name
carut [pass] record #6: wildcard records do not match names that exist with other ty
carut [note] record #7: SPF allows at most 10 DNS lookups during evaluation
carut [repair] record #8: trailing dots make a name absolute; without one it may be co
carut [pass] record #9: TXT records longer than 255 bytes are split into several str
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
