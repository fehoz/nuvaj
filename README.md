# xocic

This repository holds xocic, a dependency-free TypeScript helper that makes key fix on environment files predictable.

xocic: compact env utility for key fix (typescript)


## Links

- [Releases](https://github.com/fehoz/nuvaj/releases) and [wiki](https://github.com/fehoz/nuvaj/wiki)

## Usage

```sh
npx xocic input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because variable expansion like ${VAR} is loader-specific. A related trap is that export prefixes are accepted by some loaders and not others.

## Install

```sh
npm install github:fehoz/nuvaj
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Duplicate keys silently override earlier ones.
- Secrets end up in .env files that get committed.
- .env files have no single standard for quoting or escaping.
- Multi-line values need quotes and are often mishandled.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Variable expansion like ${VAR} is loader-specific. Export prefixes are accepted by some loaders and not others. Duplicate keys silently override earlier ones. Secrets end up in .env files that get committed. .env files have no single standard for quoting or escaping. Multi-line values need quotes and are often mishandled.

## Example report

```
xocic: variable 1: ok - variable expansion like ${VAR} is loader-specific
xocic: variable 2: fix - export prefixes are accepted by some loaders and not others
xocic: variable 3: warn - duplicate keys silently override earlier ones
xocic: variable 4: fix - secrets end up in .env files that get committed
xocic: variable 5: fix - .env files have no single standard for quoting or escaping
xocic: variable 6: warn - multi-line values need quotes and are often mishandled
xocic: variable 7: ok - variable expansion like ${VAR} is loader-specific
xocic: variable 8: ok - export prefixes are accepted by some loaders and not others
xocic: variable 9: ok - duplicate keys silently override earlier ones
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
