# kajuk

kajuk is a small Python tool for retry diff on HTTP exchanges: it reads input, reports what it finds, and exits with a clear status code.

kajuk: compact http utility for retry diff (python)


## Links

- [Releases](https://github.com/fehoz/nuvaj/releases) and [wiki](https://github.com/fehoz/nuvaj/wiki)

## Usage

```sh
python -m kajuk input.http
```

Or from code:

```python
from main import run

status = run(["--report", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: Access-Control-Allow-Origin cannot be '*' when credentials are included, and a 304 response carries no body, so validators matter.

## Install

```sh
pip install git+https://github.com/fehoz/nuvaj
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Header names are case-insensitive but some proxies still mangle them.
- Redirects drop or keep the method depending on the status code.
- Vary: Origin is needed when the allowed origin depends on the request.
- A CORS preflight is only sent for non-simple methods or headers.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Does it change my HTTP exchanges?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Small pull requests with a test case are welcome.

## Background

Access-Control-Allow-Origin cannot be '*' when credentials are included. A 304 response carries no body, so validators matter. Header names are case-insensitive but some proxies still mangle them. Redirects drop or keep the method depending on the status code. Vary: Origin is needed when the allowed origin depends on the request. A CORS preflight is only sent for non-simple methods or headers.

## Example report

```
kajuk: request 1: ok - Access-Control-Allow-Origin cannot be '*' when credentials a
kajuk: request 2: fix - a 304 response carries no body, so validators matter
kajuk: request 3: ok - header names are case-insensitive but some proxies still man
kajuk: request 4: ok - redirects drop or keep the method depending on the status co
kajuk: request 5: warn - Vary: Origin is needed when the allowed origin depends on th
kajuk: request 6: fix - a CORS preflight is only sent for non-simple methods or head
kajuk: request 7: ok - Access-Control-Allow-Origin cannot be '*' when credentials a
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
