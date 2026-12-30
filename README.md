# kivip

kivip grew out of a script I kept copying between projects to handle ttl trace in network identifiers.

kivip: compact net utility for ttl trace (python)


## Links

- [Releases](https://github.com/fehoz/nuvaj/releases) and [wiki](https://github.com/fehoz/nuvaj/wiki)

## Why

Two details cause most bugs here. First, IPv6 addresses have several valid textual forms for the same value. Second, CIDR blocks with host bits set are accepted by some tools and rejected by others.

## Usage

```sh
python -m kivip input.net
```

Or from code:

```python
from main import run

status = run(["--fix", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Private and reserved ranges change slowly but do change (RFC 6890 and successors).
- 4-byte ASNs can be written as plain integers or in asdot notation.
- Leading zeros in dotted IPv4 are octal to some libraries.
- Zone identifiers such as %eth0 are part of link-local IPv6 text.

## Install

```sh
pip install git+https://github.com/fehoz/nuvaj
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N records |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

IPv6 addresses have several valid textual forms for the same value. CIDR blocks with host bits set are accepted by some tools and rejected by others. Private and reserved ranges change slowly but do change (RFC 6890 and successors). 4-byte ASNs can be written as plain integers or in asdot notation. Leading zeros in dotted IPv4 are octal to some libraries. Zone identifiers such as %eth0 are part of link-local IPv6 text.

## Example report

```
kivip: record 1: ok - IPv6 addresses have several valid textual forms for the same
kivip: record 2: warn - CIDR blocks with host bits set are accepted by some tools an
kivip: record 3: warn - private and reserved ranges change slowly but do change (RFC
kivip: record 4: fix - 4-byte ASNs can be written as plain integers or in asdot not
kivip: record 5: warn - leading zeros in dotted IPv4 are octal to some libraries
kivip: record 6: fix - zone identifiers such as %eth0 are part of link-local IPv6 t
kivip: record 7: ok - IPv6 addresses have several valid textual forms for the same
kivip: record 8: fix - CIDR blocks with host bits set are accepted by some tools an
kivip: record 9: warn - private and reserved ranges change slowly but do change (RFC
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
