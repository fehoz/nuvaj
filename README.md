# wixuc

wixuc checks environment files for secret count problems and prints a short, stable report you can diff in CI.

wixuc: compact env utility for secret count (typescript)


## Links

- [Releases](https://github.com/fehoz/nuvaj/releases) and [wiki](https://github.com/fehoz/nuvaj/wiki)

## Install

```sh
npm install github:fehoz/nuvaj
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx wixuc input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## Why

The tool exists because multi-line values need quotes and are often mishandled. A related trap is that secrets end up in .env files that get committed.

## Edge cases it handles

- Export prefixes are accepted by some loaders and not others.
- Variable expansion like ${VAR} is loader-specific.
- .env files have no single standard for quoting or escaping.
- Duplicate keys silently override earlier ones.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Multi-line values need quotes and are often mishandled. Secrets end up in .env files that get committed. Export prefixes are accepted by some loaders and not others. Variable expansion like ${VAR} is loader-specific. .env files have no single standard for quoting or escaping. Duplicate keys silently override earlier ones.

## Example report

```
wixuc: variable 1: ok - multi-line values need quotes and are often mishandled
wixuc: variable 2: fix - secrets end up in .env files that get committed
wixuc: variable 3: ok - export prefixes are accepted by some loaders and not others
wixuc: variable 4: ok - variable expansion like ${VAR} is loader-specific
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

wixuc only handles secret count for environment files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
