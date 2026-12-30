# viwub

This repository holds viwub, a dependency-free TypeScript helper that makes token fix on checksums and digests predictable.

viwub: compact hash utility for token fix (typescript)


## Links

- [Releases](https://github.com/fehoz/nuvaj/releases) and [wiki](https://github.com/fehoz/nuvaj/wiki)

## Install

```sh
npm install github:fehoz/nuvaj
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx viwub input.hash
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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |

## Why

The tool exists because hex digests may be upper or lower case for the same value. A related trap is that the same file hashed in text mode on Windows can differ.

## Edge cases it handles

- Truncated digests are common in UIs but weaker.
- Base64 and base64url encodings differ in two characters and padding.
- SRI strings prefix the algorithm name, which plain digests lack.
- Line-ending conversion changes the hash of a text file.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my checksums and digests?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Small pull requests with a test case are welcome.

## Background

Hex digests may be upper or lower case for the same value. The same file hashed in text mode on Windows can differ. Truncated digests are common in UIs but weaker. Base64 and base64url encodings differ in two characters and padding. SRI strings prefix the algorithm name, which plain digests lack. Line-ending conversion changes the hash of a text file.

## Example report

```
viwub: digest 1: fix - hex digests may be upper or lower case for the same value
viwub: digest 2: warn - the same file hashed in text mode on Windows can differ
viwub: digest 3: fix - truncated digests are common in UIs but weaker
viwub: digest 4: fix - base64 and base64url encodings differ in two characters and 
viwub: digest 5: warn - SRI strings prefix the algorithm name, which plain digests l
viwub: digest 6: ok - line-ending conversion changes the hash of a text file
viwub: digest 7: warn - hex digests may be upper or lower case for the same value
viwub: digest 8: ok - the same file hashed in text mode on Windows can differ
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
