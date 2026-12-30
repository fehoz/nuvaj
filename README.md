# vodah

This repository holds vodah, a dependency-free Python helper that makes index diff on SQL statements predictable.

vodah: compact sql utility for index diff (python)


## Links

- [Releases](https://github.com/fehoz/nuvaj/releases) and [wiki](https://github.com/fehoz/nuvaj/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/nuvaj
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m vodah input.sql
```

Or from code:

```python
from main import run

status = run(["--report", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N statements |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |

## Why

Two details cause most bugs here. First, keywords are case-insensitive but identifiers may not be. Second, a trailing semicolon is optional in some clients and required in others.

## Edge cases it handles

- NULL comparisons need IS NULL, not =.
- Comments can hide parts of a statement from naive splitters.
- String literals may contain semicolons.

## FAQ

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Keywords are case-insensitive but identifiers may not be. A trailing semicolon is optional in some clients and required in others. NULL comparisons need IS NULL, not =. Comments can hide parts of a statement from naive splitters. String literals may contain semicolons. Identifier quoting differs between dialects (double quotes, backticks, brackets).

## Example report

```
vodah: statement 1: fix - keywords are case-insensitive but identifiers may not be
vodah: statement 2: ok - a trailing semicolon is optional in some clients and require
vodah: statement 3: fix - NULL comparisons need IS NULL, not =
vodah: statement 4: fix - comments can hide parts of a statement from naive splitters
vodah: statement 5: warn - string literals may contain semicolons
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

vodah only handles index diff for SQL statements. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
