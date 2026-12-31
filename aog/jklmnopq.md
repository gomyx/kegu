# dabam

dabam exists because dsdigest glance on DNS records kept going wrong in our scripts.

dabam - dsdigest glance for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/kegu/releases) and [wiki](https://github.com/gomyx/kegu/wiki)

## Running it

```sh
npx dabam sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: a CNAME cannot coexist with other records at the same name. Also, TXT records longer than 255 bytes are split into several strings.

## Getting it

```sh
npm install github:gomyx/kegu
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Trailing dots make a name absolute; without one it may be completed with a search domain.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- SPF allows at most 10 DNS lookups during evaluation.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--limit N` | inspect at most N records |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

A CNAME cannot coexist with other records at the same name. TXT records longer than 255 bytes are split into several strings. Trailing dots make a name absolute; without one it may be completed with a search domain. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. SPF allows at most 10 DNS lookups during evaluation. Wildcard records do not match names that exist with other types.

## Sample output

```
dabam [repair] record #1: a CNAME cannot coexist with other records at the same name
dabam [repair] record #2: TXT records longer than 255 bytes are split into several str
dabam [pass] record #3: trailing dots make a name absolute; without one it may be co
dabam [pass] record #4: TTLs are cached by resolvers, so lowering one takes effect o
dabam [pass] record #5: SPF allows at most 10 DNS lookups during evaluation
dabam [repair] record #6: wildcard records do not match names that exist with other ty
dabam [note] record #7: a CNAME cannot coexist with other records at the same name
dabam [pass] record #8: TXT records longer than 255 bytes are split into several str
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
