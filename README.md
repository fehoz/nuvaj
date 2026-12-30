# lazog

lazog is a small Python tool for unicode watch on text strings: it reads input, reports what it finds, and exits with a clear status code.

lazog: compact text utility for unicode watch (python)


## Links

- [Releases](https://github.com/fehoz/nuvaj/releases) and [wiki](https://github.com/fehoz/nuvaj/wiki)

## Why

Two details cause most bugs here. First, case folding is not the same as lowercasing for some scripts. Second, a similarity ratio needs a stated denominator to be comparable.

## Install

```sh
pip install git+https://github.com/fehoz/nuvaj
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m lazog input.txt
```

Or from code:

```python
from main import run

status = run(["--report", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N strings |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- Grapheme clusters, not code points, are what users see as characters.
- Whitespace includes more than space and tab in Unicode.
- The longest common subsequence is quadratic in time without pruning.
- Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams strings where the format allows, so memory stays roughly flat.

**Does it change my text strings?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Case folding is not the same as lowercasing for some scripts. A similarity ratio needs a stated denominator to be comparable. Grapheme clusters, not code points, are what users see as characters. Whitespace includes more than space and tab in Unicode. The longest common subsequence is quadratic in time without pruning. Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## Example report

```
lazog: string 1: warn - case folding is not the same as lowercasing for some scripts
lazog: string 2: ok - a similarity ratio needs a stated denominator to be comparab
lazog: string 3: fix - grapheme clusters, not code points, are what users see as ch
lazog: string 4: ok - whitespace includes more than space and tab in Unicode
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
