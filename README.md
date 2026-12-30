# mexob

mexob grew out of a script I kept copying between projects to handle row count in CSV files.

mexob: compact csv utility for row count (python)


## Links

- [Releases](https://github.com/fehoz/nuvaj/releases) and [wiki](https://github.com/fehoz/nuvaj/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: mixed line endings appear when files are concatenated, and Excel adds a BOM and may use semicolons in some locales.

## Usage

```sh
python -m mexob input.csv
```

Or from code:

```python
from main import run

status = run(["--report", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Numeric-looking IDs lose leading zeros when opened in spreadsheets.
- Empty trailing columns change the field count per row.
- RFC 4180 is followed loosely; quoted newlines inside fields are common.

## Install

```sh
pip install git+https://github.com/fehoz/nuvaj
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N rows |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It does not try to repair every malformed row; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Mixed line endings appear when files are concatenated. Excel adds a BOM and may use semicolons in some locales. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Empty trailing columns change the field count per row. RFC 4180 is followed loosely; quoted newlines inside fields are common. Header names often differ only in case, spaces or punctuation.

## Example report

```
mexob: row 1: ok - mixed line endings appear when files are concatenated
mexob: row 2: warn - Excel adds a BOM and may use semicolons in some locales
mexob: row 3: ok - numeric-looking IDs lose leading zeros when opened in spread
mexob: row 4: warn - empty trailing columns change the field count per row
mexob: row 5: fix - RFC 4180 is followed loosely; quoted newlines inside fields 
mexob: row 6: fix - header names often differ only in case, spaces or punctuatio
mexob: row 7: ok - mixed line endings appear when files are concatenated
mexob: row 8: ok - Excel adds a BOM and may use semicolons in some locales
mexob: row 9: warn - numeric-looking IDs lose leading zeros when opened in spread
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

mexob only handles row count for CSV files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
