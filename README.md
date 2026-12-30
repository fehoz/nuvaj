# votos

votos checks JSON documents for bigint score problems and prints a short, stable report you can diff in CI.

votos: compact json utility for bigint score (typescript)


## Links

- [Releases](https://github.com/fehoz/nuvaj/releases) and [wiki](https://github.com/fehoz/nuvaj/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: key order is not significant, so canonical output needs an explicit sort, and NaN and Infinity are not valid JSON even though JavaScript can print them.

## Install

```sh
npm install github:fehoz/nuvaj
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx votos input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N documents |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Edge cases it handles

- Integers above 2^53 lose precision when parsed as IEEE-754 doubles.
- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.
- Deeply nested arrays can exhaust a recursive parser's stack.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams documents where the format allows, so memory stays roughly flat.


## Limitations

It does not try to repair every malformed document; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

Key order is not significant, so canonical output needs an explicit sort. NaN and Infinity are not valid JSON even though JavaScript can print them. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Deeply nested arrays can exhaust a recursive parser's stack. A UTF-8 byte order mark before the first brace breaks many strict parsers.

## Example report

```
votos: document 1: ok - key order is not significant, so canonical output needs an e
votos: document 2: ok - NaN and Infinity are not valid JSON even though JavaScript c
votos: document 3: fix - integers above 2^53 lose precision when parsed as IEEE-754 d
votos: document 4: warn - duplicate object keys are legal per RFC 8259 but most parser
votos: document 5: ok - deeply nested arrays can exhaust a recursive parser's stack
votos: document 6: fix - a UTF-8 byte order mark before the first brace breaks many s
votos: document 7: fix - key order is not significant, so canonical output needs an e
votos: document 8: ok - NaN and Infinity are not valid JSON even though JavaScript c
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
