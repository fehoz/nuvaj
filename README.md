# fakez

This repository holds fakez, a dependency-free Python helper that makes cors map on HTTP exchanges predictable.

fakez: compact http utility for cors map (python)


## Links

- [Releases](https://github.com/fehoz/nuvaj/releases) and [wiki](https://github.com/fehoz/nuvaj/wiki)

## Why

The tool exists because a CORS preflight is only sent for non-simple methods or headers. A related trap is that a 304 response carries no body, so validators matter.

## Install

```sh
pip install git+https://github.com/fehoz/nuvaj
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m fakez input.http
```

Or from code:

```python
from main import run

status = run(["--report", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N requests |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- Vary: Origin is needed when the allowed origin depends on the request.
- Header names are case-insensitive but some proxies still mangle them.
- Redirects drop or keep the method depending on the status code.
- Access-Control-Allow-Origin cannot be '*' when credentials are included.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.


## Limitations

It does not try to repair every malformed request; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

A CORS preflight is only sent for non-simple methods or headers. A 304 response carries no body, so validators matter. Vary: Origin is needed when the allowed origin depends on the request. Header names are case-insensitive but some proxies still mangle them. Redirects drop or keep the method depending on the status code. Access-Control-Allow-Origin cannot be '*' when credentials are included.

## Example report

```
fakez: request 1: fix - a CORS preflight is only sent for non-simple methods or head
fakez: request 2: ok - a 304 response carries no body, so validators matter
fakez: request 3: ok - Vary: Origin is needed when the allowed origin depends on th
fakez: request 4: ok - header names are case-insensitive but some proxies still man
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
