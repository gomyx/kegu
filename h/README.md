# bajib

bajib is a Python utility that inspects email addresses and headers for autoreply sanity issues and returns a precise exit code.

bajib - autoreply sanity for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/kegu/releases) and [wiki](https://github.com/gomyx/kegu/wiki)

## Motivation

Background. Internationalized addresses need SMTPUTF8 support end to end. On top of that, the local part is case-sensitive by spec but almost never in practice.

## Running it

```sh
python -m bajib sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Header lines must be folded under 998 characters.
- Plus addressing (user+tag) is supported by many providers but not all.
- Display names with commas must be quoted.

## Getting it

```sh
pip install git+https://github.com/gomyx/kegu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N addresss |

## Known gaps

Malformed addresss are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

Internationalized addresses need SMTPUTF8 support end to end. The local part is case-sensitive by spec but almost never in practice. Header lines must be folded under 998 characters. Plus addressing (user+tag) is supported by many providers but not all. Display names with commas must be quoted. A valid syntax says nothing about whether the mailbox exists.

## Sample output

```
bajib [repair] address #1: internationalized addresses need SMTPUTF8 support end to end
bajib [note] address #2: the local part is case-sensitive by spec but almost never in
bajib [note] address #3: header lines must be folded under 998 characters
bajib [note] address #4: plus addressing (user+tag) is supported by many providers bu
bajib [note] address #5: display names with commas must be quoted
bajib [repair] address #6: a valid syntax says nothing about whether the mailbox exists
bajib [pass] address #7: internationalized addresses need SMTPUTF8 support end to end
bajib [repair] address #8: the local part is case-sensitive by spec but almost never in
bajib [pass] address #9: header lines must be folded under 998 characters
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

bajib only handles autoreply sanity for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
