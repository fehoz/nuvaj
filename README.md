# lerid

This repository holds lerid, a dependency-free Python helper that makes dedup count on log files predictable.

lerid: compact log utility for dedup count (python)


## Links

- [Releases](https://github.com/fehoz/nuvaj/releases) and [wiki](https://github.com/fehoz/nuvaj/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/nuvaj
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m lerid input.log
```

Or from code:

```python
from main import run

status = run(["--fix", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N lines |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: log rotation can split one event across two files, and multi-line stack traces break line-oriented tools.

## Edge cases it handles

- Time zones are often implied rather than written.
- Timestamps come in several formats in the same file once services are mixed.
- ANSI colour codes end up in files when a TTY is detected wrongly.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my log files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Log rotation can split one event across two files. Multi-line stack traces break line-oriented tools. Time zones are often implied rather than written. Timestamps come in several formats in the same file once services are mixed. ANSI colour codes end up in files when a TTY is detected wrongly. Trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Example report

```
lerid: line 1: warn - log rotation can split one event across two files
lerid: line 2: ok - multi-line stack traces break line-oriented tools
lerid: line 3: fix - time zones are often implied rather than written
lerid: line 4: ok - timestamps come in several formats in the same file once ser
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
