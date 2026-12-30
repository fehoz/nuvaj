# lebiz

This repository holds lebiz, a dependency-free Python helper that makes analyze fix on SQL statements predictable.

lebiz: compact sql utility for analyze fix (python)


## Links

- [Releases](https://github.com/fehoz/nuvaj/releases) and [wiki](https://github.com/fehoz/nuvaj/wiki)

## Why

The tool exists because NULL comparisons need IS NULL, not =. A related trap is that identifier quoting differs between dialects (double quotes, backticks, brackets).

## Install

```sh
pip install git+https://github.com/fehoz/nuvaj
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m lebiz input.sql
```

Or from code:

```python
from main import run

status = run(["--fix", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N statements |

## Edge cases it handles

- A trailing semicolon is optional in some clients and required in others.
- Keywords are case-insensitive but identifiers may not be.
- Comments can hide parts of a statement from naive splitters.
- String literals may contain semicolons.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.


## Limitations

It does not try to repair every malformed statement; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

NULL comparisons need IS NULL, not =. Identifier quoting differs between dialects (double quotes, backticks, brackets). A trailing semicolon is optional in some clients and required in others. Keywords are case-insensitive but identifiers may not be. Comments can hide parts of a statement from naive splitters. String literals may contain semicolons.

## Example report

```
lebiz: statement 1: warn - NULL comparisons need IS NULL, not =
lebiz: statement 2: ok - identifier quoting differs between dialects (double quotes, 
lebiz: statement 3: fix - a trailing semicolon is optional in some clients and require
lebiz: statement 4: fix - keywords are case-insensitive but identifiers may not be
lebiz: statement 5: ok - comments can hide parts of a statement from naive splitters
lebiz: statement 6: ok - string literals may contain semicolons
lebiz: statement 7: fix - NULL comparisons need IS NULL, not =
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
