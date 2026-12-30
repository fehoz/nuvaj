# xilig

xilig is a small Python tool for subnet score on network identifiers: it reads input, reports what it finds, and exits with a clear status code.

xilig: compact net utility for subnet score (python)


## Links

- [Releases](https://github.com/fehoz/nuvaj/releases) and [wiki](https://github.com/fehoz/nuvaj/wiki)

## Usage

```sh
python -m xilig input.net
```

Or from code:

```python
from main import run

status = run(["--strict", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: zone identifiers such as %eth0 are part of link-local IPv6 text, and private and reserved ranges change slowly but do change (RFC 6890 and successors).

## Install

```sh
pip install git+https://github.com/fehoz/nuvaj
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- 4-byte ASNs can be written as plain integers or in asdot notation.
- IPv6 addresses have several valid textual forms for the same value.
- CIDR blocks with host bits set are accepted by some tools and rejected by others.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N records |
| `--stdin` | read from standard input instead of a file |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**What about very large inputs?**
It streams records where the format allows, so memory stays roughly flat.

**Does it change my network identifiers?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Small pull requests with a test case are welcome.

## Background

Zone identifiers such as %eth0 are part of link-local IPv6 text. Private and reserved ranges change slowly but do change (RFC 6890 and successors). 4-byte ASNs can be written as plain integers or in asdot notation. IPv6 addresses have several valid textual forms for the same value. CIDR blocks with host bits set are accepted by some tools and rejected by others. Leading zeros in dotted IPv4 are octal to some libraries.

## Example report

```
xilig: record 1: fix - zone identifiers such as %eth0 are part of link-local IPv6 t
xilig: record 2: fix - private and reserved ranges change slowly but do change (RFC
xilig: record 3: warn - 4-byte ASNs can be written as plain integers or in asdot not
xilig: record 4: warn - IPv6 addresses have several valid textual forms for the same
xilig: record 5: ok - CIDR blocks with host bits set are accepted by some tools an
xilig: record 6: warn - leading zeros in dotted IPv4 are octal to some libraries
xilig: record 7: ok - zone identifiers such as %eth0 are part of link-local IPv6 t
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
