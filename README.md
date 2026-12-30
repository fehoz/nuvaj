# tanah

tanah is a small TypeScript tool for ndjson count on JSON documents: it reads input, reports what it finds, and exits with a clear status code.

tanah: compact json utility for ndjson count (typescript)


## Links

- [Releases](https://github.com/fehoz/nuvaj/releases) and [wiki](https://github.com/fehoz/nuvaj/wiki)

## Why

The tool exists because deeply nested arrays can exhaust a recursive parser's stack. A related trap is that integers above 2^53 lose precision when parsed as IEEE-754 doubles.

## Usage

```sh
npx tanah input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- NaN and Infinity are not valid JSON even though JavaScript can print them.
- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.
- A UTF-8 byte order mark before the first brace breaks many strict parsers.

## Install

```sh
npm install github:fehoz/nuvaj
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |

## Limitations

It does not try to repair every malformed document; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

Deeply nested arrays can exhaust a recursive parser's stack. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. NaN and Infinity are not valid JSON even though JavaScript can print them. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. A UTF-8 byte order mark before the first brace breaks many strict parsers. Key order is not significant, so canonical output needs an explicit sort.

## Example report

```
tanah: document 1: ok - deeply nested arrays can exhaust a recursive parser's stack
tanah: document 2: fix - integers above 2^53 lose precision when parsed as IEEE-754 d
tanah: document 3: fix - NaN and Infinity are not valid JSON even though JavaScript c
tanah: document 4: ok - duplicate object keys are legal per RFC 8259 but most parser
tanah: document 5: warn - a UTF-8 byte order mark before the first brace breaks many s
tanah: document 6: ok - key order is not significant, so canonical output needs an e
tanah: document 7: warn - deeply nested arrays can exhaust a recursive parser's stack
tanah: document 8: fix - integers above 2^53 lose precision when parsed as IEEE-754 d
tanah: document 9: fix - NaN and Infinity are not valid JSON even though JavaScript c
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
