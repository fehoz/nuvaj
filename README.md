# lawoz

lawoz is a small Python tool for trailing diff on CSV files: it reads input, reports what it finds, and exits with a clear status code.

lawoz: compact csv utility for trailing diff (python)


## Links

- [Releases](https://github.com/fehoz/nuvaj/releases) and [wiki](https://github.com/fehoz/nuvaj/wiki)

## Usage

```sh
python -m lawoz input.csv
```

Or from code:

```python
from main import run

status = run(["--report", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: header names often differ only in case, spaces or punctuation, and numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Install

```sh
pip install git+https://github.com/fehoz/nuvaj
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Mixed line endings appear when files are concatenated.
- Excel adds a BOM and may use semicolons in some locales.
- Empty trailing columns change the field count per row.
- RFC 4180 is followed loosely; quoted newlines inside fields are common.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N rows |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Small pull requests with a test case are welcome.

## Background

Header names often differ only in case, spaces or punctuation. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Mixed line endings appear when files are concatenated. Excel adds a BOM and may use semicolons in some locales. Empty trailing columns change the field count per row. RFC 4180 is followed loosely; quoted newlines inside fields are common.

## Example report

```
lawoz: row 1: fix - header names often differ only in case, spaces or punctuatio
lawoz: row 2: fix - numeric-looking IDs lose leading zeros when opened in spread
lawoz: row 3: fix - mixed line endings appear when files are concatenated
lawoz: row 4: ok - Excel adds a BOM and may use semicolons in some locales
lawoz: row 5: ok - empty trailing columns change the field count per row
lawoz: row 6: fix - RFC 4180 is followed loosely; quoted newlines inside fields 
lawoz: row 7: fix - header names often differ only in case, spaces or punctuatio
lawoz: row 8: warn - numeric-looking IDs lose leading zeros when opened in spread
lawoz: row 9: ok - mixed line endings appear when files are concatenated
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
