# kiweh

This repository holds kiweh, a dependency-free TypeScript helper that makes req map on environment files predictable.

kiweh: compact env utility for req map (typescript)


## Links

- [Releases](https://github.com/fehoz/nuvaj/releases) and [wiki](https://github.com/fehoz/nuvaj/wiki)

## Why

The tool exists because secrets end up in .env files that get committed. A related trap is that variable expansion like ${VAR} is loader-specific.

## Install

```sh
npm install github:fehoz/nuvaj
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx kiweh input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N variables |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- Duplicate keys silently override earlier ones.
- Export prefixes are accepted by some loaders and not others.
- Multi-line values need quotes and are often mishandled.
- .env files have no single standard for quoting or escaping.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Secrets end up in .env files that get committed. Variable expansion like ${VAR} is loader-specific. Duplicate keys silently override earlier ones. Export prefixes are accepted by some loaders and not others. Multi-line values need quotes and are often mishandled. .env files have no single standard for quoting or escaping.

## Example report

```
kiweh: variable 1: ok - secrets end up in .env files that get committed
kiweh: variable 2: fix - variable expansion like ${VAR} is loader-specific
kiweh: variable 3: ok - duplicate keys silently override earlier ones
kiweh: variable 4: warn - export prefixes are accepted by some loaders and not others
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

## Scope

kiweh only handles req map for environment files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
