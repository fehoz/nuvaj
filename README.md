# mahoq

mahoq is a small Python tool for bogon watch on network identifiers: it reads input, reports what it finds, and exits with a clear status code.

mahoq: compact net utility for bogon watch (python)


## Links

- [Releases](https://github.com/fehoz/nuvaj/releases) and [wiki](https://github.com/fehoz/nuvaj/wiki)

## Usage

```sh
python -m mahoq input.net
```

Or from code:

```python
from main import run

status = run(["--report", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: leading zeros in dotted IPv4 are octal to some libraries, and CIDR blocks with host bits set are accepted by some tools and rejected by others.

## Install

```sh
pip install git+https://github.com/fehoz/nuvaj
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Zone identifiers such as %eth0 are part of link-local IPv6 text.
- Private and reserved ranges change slowly but do change (RFC 6890 and successors).
- 4-byte ASNs can be written as plain integers or in asdot notation.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my network identifiers?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Small pull requests with a test case are welcome.

## Background

Leading zeros in dotted IPv4 are octal to some libraries. CIDR blocks with host bits set are accepted by some tools and rejected by others. Zone identifiers such as %eth0 are part of link-local IPv6 text. Private and reserved ranges change slowly but do change (RFC 6890 and successors). 4-byte ASNs can be written as plain integers or in asdot notation. IPv6 addresses have several valid textual forms for the same value.

## Example report

```
mahoq: record 1: warn - leading zeros in dotted IPv4 are octal to some libraries
mahoq: record 2: warn - CIDR blocks with host bits set are accepted by some tools an
mahoq: record 3: warn - zone identifiers such as %eth0 are part of link-local IPv6 t
mahoq: record 4: fix - private and reserved ranges change slowly but do change (RFC
mahoq: record 5: fix - 4-byte ASNs can be written as plain integers or in asdot not
mahoq: record 6: ok - IPv6 addresses have several valid textual forms for the same
mahoq: record 7: ok - leading zeros in dotted IPv4 are octal to some libraries
mahoq: record 8: warn - CIDR blocks with host bits set are accepted by some tools an
mahoq: record 9: fix - zone identifiers such as %eth0 are part of link-local IPv6 t
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
