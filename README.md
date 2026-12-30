# kodow

kodow checks SQL statements for vacuum summary problems and prints a short, stable report you can diff in CI.

kodow: compact sql utility for vacuum summary (python)


## Links

- [Releases](https://github.com/fehoz/nuvaj/releases) and [wiki](https://github.com/fehoz/nuvaj/wiki)

## Why

The tool exists because identifier quoting differs between dialects (double quotes, backticks, brackets). A related trap is that NULL comparisons need IS NULL, not =.

## Install

```sh
pip install git+https://github.com/fehoz/nuvaj
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m kodow input.sql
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
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N statements |

## Edge cases it handles

- A trailing semicolon is optional in some clients and required in others.
- Comments can hide parts of a statement from naive splitters.
- Keywords are case-insensitive but identifiers may not be.
- String literals may contain semicolons.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Limitations

It does not try to repair every malformed statement; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

Identifier quoting differs between dialects (double quotes, backticks, brackets). NULL comparisons need IS NULL, not =. A trailing semicolon is optional in some clients and required in others. Comments can hide parts of a statement from naive splitters. Keywords are case-insensitive but identifiers may not be. String literals may contain semicolons.

## Example report

```
kodow: statement 1: warn - identifier quoting differs between dialects (double quotes, 
kodow: statement 2: fix - NULL comparisons need IS NULL, not =
kodow: statement 3: warn - a trailing semicolon is optional in some clients and require
kodow: statement 4: fix - comments can hide parts of a statement from naive splitters
kodow: statement 5: warn - keywords are case-insensitive but identifiers may not be
kodow: statement 6: fix - string literals may contain semicolons
kodow: statement 7: fix - identifier quoting differs between dialects (double quotes, 
kodow: statement 8: warn - NULL comparisons need IS NULL, not =
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
