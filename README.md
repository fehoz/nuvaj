# lolic

lolic checks CSV files for utf8 audit problems and prints a short, stable report you can diff in CI.

lolic: compact csv utility for utf8 audit (python)


## Links

- [Releases](https://github.com/fehoz/nuvaj/releases) and [wiki](https://github.com/fehoz/nuvaj/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/nuvaj
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m lolic input.csv
```

Or from code:

```python
from main import run

status = run(["--report", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N rows |

## Why

The tool exists because empty trailing columns change the field count per row. A related trap is that mixed line endings appear when files are concatenated.

## Edge cases it handles

- Excel adds a BOM and may use semicolons in some locales.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets.
- Header names often differ only in case, spaces or punctuation.

## FAQ

**What about very large inputs?**
It streams rows where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my CSV files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Empty trailing columns change the field count per row. Mixed line endings appear when files are concatenated. Excel adds a BOM and may use semicolons in some locales. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Header names often differ only in case, spaces or punctuation. RFC 4180 is followed loosely; quoted newlines inside fields are common.

## Example report

```
lolic: row 1: ok - empty trailing columns change the field count per row
lolic: row 2: fix - mixed line endings appear when files are concatenated
lolic: row 3: fix - Excel adds a BOM and may use semicolons in some locales
lolic: row 4: fix - numeric-looking IDs lose leading zeros when opened in spread
lolic: row 5: fix - header names often differ only in case, spaces or punctuatio
lolic: row 6: ok - RFC 4180 is followed loosely; quoted newlines inside fields 
lolic: row 7: fix - empty trailing columns change the field count per row
lolic: row 8: fix - mixed line endings appear when files are concatenated
lolic: row 9: ok - Excel adds a BOM and may use semicolons in some locales
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
