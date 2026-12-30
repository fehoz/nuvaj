# demuk

demuk is a small TypeScript tool for token watch on checksums and digests: it reads input, reports what it finds, and exits with a clear status code.

demuk: compact hash utility for token watch (typescript)


## Links

- [Releases](https://github.com/fehoz/nuvaj/releases) and [wiki](https://github.com/fehoz/nuvaj/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: line-ending conversion changes the hash of a text file, and truncated digests are common in UIs but weaker.

## Usage

```sh
npx demuk input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Base64 and base64url encodings differ in two characters and padding.
- SRI strings prefix the algorithm name, which plain digests lack.
- The same file hashed in text mode on Windows can differ.
- Hex digests may be upper or lower case for the same value.

## Install

```sh
npm install github:fehoz/nuvaj
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N digests |
| `--stdin` | read from standard input instead of a file |

## Limitations

It does not try to repair every malformed digest; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Line-ending conversion changes the hash of a text file. Truncated digests are common in UIs but weaker. Base64 and base64url encodings differ in two characters and padding. SRI strings prefix the algorithm name, which plain digests lack. The same file hashed in text mode on Windows can differ. Hex digests may be upper or lower case for the same value.

## Example report

```
demuk: digest 1: warn - line-ending conversion changes the hash of a text file
demuk: digest 2: ok - truncated digests are common in UIs but weaker
demuk: digest 3: ok - base64 and base64url encodings differ in two characters and 
demuk: digest 4: ok - SRI strings prefix the algorithm name, which plain digests l
demuk: digest 5: ok - the same file hashed in text mode on Windows can differ
demuk: digest 6: warn - hex digests may be upper or lower case for the same value
demuk: digest 7: fix - line-ending conversion changes the hash of a text file
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
