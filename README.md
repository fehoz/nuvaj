# rufev

rufev checks checksums and digests for uuid audit problems and prints a short, stable report you can diff in CI.

rufev: compact hash utility for uuid audit (typescript)


## Links

- [Releases](https://github.com/fehoz/nuvaj/releases) and [wiki](https://github.com/fehoz/nuvaj/wiki)

## Why

Two details cause most bugs here. First, hex digests may be upper or lower case for the same value. Second, SRI strings prefix the algorithm name, which plain digests lack.

## Install

```sh
npm install github:fehoz/nuvaj
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx rufev input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N digests |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |

## Edge cases it handles

- Line-ending conversion changes the hash of a text file.
- Base64 and base64url encodings differ in two characters and padding.
- Truncated digests are common in UIs but weaker.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Hex digests may be upper or lower case for the same value. SRI strings prefix the algorithm name, which plain digests lack. Line-ending conversion changes the hash of a text file. Base64 and base64url encodings differ in two characters and padding. Truncated digests are common in UIs but weaker. The same file hashed in text mode on Windows can differ.

## Example report

```
rufev: digest 1: warn - hex digests may be upper or lower case for the same value
rufev: digest 2: fix - SRI strings prefix the algorithm name, which plain digests l
rufev: digest 3: warn - line-ending conversion changes the hash of a text file
rufev: digest 4: ok - base64 and base64url encodings differ in two characters and 
rufev: digest 5: fix - truncated digests are common in UIs but weaker
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

rufev only handles uuid audit for checksums and digests. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
