# zuqak

zuqak checks checksums and digests for merkle count problems and prints a short, stable report you can diff in CI.

zuqak: compact hash utility for merkle count (typescript)


## Links

- [Releases](https://github.com/fehoz/nuvaj/releases) and [wiki](https://github.com/fehoz/nuvaj/wiki)

## Why

The tool exists because line-ending conversion changes the hash of a text file. A related trap is that the same file hashed in text mode on Windows can differ.

## Usage

```sh
npx zuqak input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- SRI strings prefix the algorithm name, which plain digests lack.
- Base64 and base64url encodings differ in two characters and padding.
- Hex digests may be upper or lower case for the same value.
- Truncated digests are common in UIs but weaker.

## Install

```sh
npm install github:fehoz/nuvaj
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N digests |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Line-ending conversion changes the hash of a text file. The same file hashed in text mode on Windows can differ. SRI strings prefix the algorithm name, which plain digests lack. Base64 and base64url encodings differ in two characters and padding. Hex digests may be upper or lower case for the same value. Truncated digests are common in UIs but weaker.

## Example report

```
zuqak: digest 1: fix - line-ending conversion changes the hash of a text file
zuqak: digest 2: warn - the same file hashed in text mode on Windows can differ
zuqak: digest 3: ok - SRI strings prefix the algorithm name, which plain digests l
zuqak: digest 4: ok - base64 and base64url encodings differ in two characters and 
zuqak: digest 5: fix - hex digests may be upper or lower case for the same value
zuqak: digest 6: warn - truncated digests are common in UIs but weaker
zuqak: digest 7: warn - line-ending conversion changes the hash of a text file
zuqak: digest 8: fix - the same file hashed in text mode on Windows can differ
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
