# wuted

wuted is a small TypeScript tool for size trace on JSON documents: it reads input, reports what it finds, and exits with a clear status code.

wuted: compact json utility for size trace (typescript)


## Links

- [Releases](https://github.com/fehoz/nuvaj/releases) and [wiki](https://github.com/fehoz/nuvaj/wiki)

## Why

Two details cause most bugs here. First, key order is not significant, so canonical output needs an explicit sort. Second, integers above 2^53 lose precision when parsed as IEEE-754 doubles.

## Usage

```sh
npx wuted input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.
- Deeply nested arrays can exhaust a recursive parser's stack.
- NaN and Infinity are not valid JSON even though JavaScript can print them.

## Install

```sh
npm install github:fehoz/nuvaj
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N documents |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Key order is not significant, so canonical output needs an explicit sort. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Deeply nested arrays can exhaust a recursive parser's stack. NaN and Infinity are not valid JSON even though JavaScript can print them. A UTF-8 byte order mark before the first brace breaks many strict parsers.

## Example report

```
wuted: document 1: ok - key order is not significant, so canonical output needs an e
wuted: document 2: fix - integers above 2^53 lose precision when parsed as IEEE-754 d
wuted: document 3: fix - duplicate object keys are legal per RFC 8259 but most parser
wuted: document 4: warn - deeply nested arrays can exhaust a recursive parser's stack
wuted: document 5: warn - NaN and Infinity are not valid JSON even though JavaScript c
wuted: document 6: ok - a UTF-8 byte order mark before the first brace breaks many s
wuted: document 7: ok - key order is not significant, so canonical output needs an e
wuted: document 8: fix - integers above 2^53 lose precision when parsed as IEEE-754 d
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
