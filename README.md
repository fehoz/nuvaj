# kevij

kevij is a small Python tool for page guard on SQL statements: it reads input, reports what it finds, and exits with a clear status code.

kevij: compact sql utility for page guard (python)


## Links

- [Releases](https://github.com/fehoz/nuvaj/releases) and [wiki](https://github.com/fehoz/nuvaj/wiki)

## Usage

```sh
python -m kevij input.sql
```

Or from code:

```python
from main import run

status = run(["--fix", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, keywords are case-insensitive but identifiers may not be. Second, identifier quoting differs between dialects (double quotes, backticks, brackets).

## Install

```sh
pip install git+https://github.com/fehoz/nuvaj
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Comments can hide parts of a statement from naive splitters.
- NULL comparisons need IS NULL, not =.
- A trailing semicolon is optional in some clients and required in others.
- String literals may contain semicolons.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Keywords are case-insensitive but identifiers may not be. Identifier quoting differs between dialects (double quotes, backticks, brackets). Comments can hide parts of a statement from naive splitters. NULL comparisons need IS NULL, not =. A trailing semicolon is optional in some clients and required in others. String literals may contain semicolons.

## Example report

```
kevij: statement 1: fix - keywords are case-insensitive but identifiers may not be
kevij: statement 2: fix - identifier quoting differs between dialects (double quotes, 
kevij: statement 3: fix - comments can hide parts of a statement from naive splitters
kevij: statement 4: warn - NULL comparisons need IS NULL, not =
kevij: statement 5: warn - a trailing semicolon is optional in some clients and require
kevij: statement 6: fix - string literals may contain semicolons
kevij: statement 7: ok - keywords are case-insensitive but identifiers may not be
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
