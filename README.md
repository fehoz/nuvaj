# kuxob

This repository holds kuxob, a dependency-free TypeScript helper that makes sort audit on JSON documents predictable.

kuxob: compact json utility for sort audit (typescript)


## Links

- [Releases](https://github.com/fehoz/nuvaj/releases) and [wiki](https://github.com/fehoz/nuvaj/wiki)

## Install

```sh
npm install github:fehoz/nuvaj
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx kuxob input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N documents |
| `--report json` | print findings as one JSON object per line |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: deeply nested arrays can exhaust a recursive parser's stack, and integers above 2^53 lose precision when parsed as IEEE-754 doubles.

## Edge cases it handles

- Key order is not significant, so canonical output needs an explicit sort.
- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.
- A UTF-8 byte order mark before the first brace breaks many strict parsers.

## FAQ

**What about very large inputs?**
It streams documents where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Deeply nested arrays can exhaust a recursive parser's stack. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. Key order is not significant, so canonical output needs an explicit sort. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. A UTF-8 byte order mark before the first brace breaks many strict parsers. NaN and Infinity are not valid JSON even though JavaScript can print them.

## Example report

```
kuxob: document 1: warn - deeply nested arrays can exhaust a recursive parser's stack
kuxob: document 2: warn - integers above 2^53 lose precision when parsed as IEEE-754 d
kuxob: document 3: fix - key order is not significant, so canonical output needs an e
kuxob: document 4: ok - duplicate object keys are legal per RFC 8259 but most parser
kuxob: document 5: warn - a UTF-8 byte order mark before the first brace breaks many s
kuxob: document 6: warn - NaN and Infinity are not valid JSON even though JavaScript c
kuxob: document 7: fix - deeply nested arrays can exhaust a recursive parser's stack
kuxob: document 8: fix - integers above 2^53 lose precision when parsed as IEEE-754 d
kuxob: document 9: ok - key order is not significant, so canonical output needs an e
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
