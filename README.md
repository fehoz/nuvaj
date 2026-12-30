# lagup

lagup checks environment files for ini watch problems and prints a short, stable report you can diff in CI.

lagup: compact env utility for ini watch (typescript)


## Links

- [Releases](https://github.com/fehoz/nuvaj/releases) and [wiki](https://github.com/fehoz/nuvaj/wiki)

## Why

The tool exists because .env files have no single standard for quoting or escaping. A related trap is that duplicate keys silently override earlier ones.

## Usage

```sh
npx lagup input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Export prefixes are accepted by some loaders and not others.
- Variable expansion like ${VAR} is loader-specific.
- Secrets end up in .env files that get committed.

## Install

```sh
npm install github:fehoz/nuvaj
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N variables |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

.env files have no single standard for quoting or escaping. Duplicate keys silently override earlier ones. Export prefixes are accepted by some loaders and not others. Variable expansion like ${VAR} is loader-specific. Secrets end up in .env files that get committed. Multi-line values need quotes and are often mishandled.

## Example report

```
lagup: variable 1: warn - .env files have no single standard for quoting or escaping
lagup: variable 2: fix - duplicate keys silently override earlier ones
lagup: variable 3: ok - export prefixes are accepted by some loaders and not others
lagup: variable 4: warn - variable expansion like ${VAR} is loader-specific
lagup: variable 5: warn - secrets end up in .env files that get committed
lagup: variable 6: warn - multi-line values need quotes and are often mishandled
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

## Scope

lagup only handles ini watch for environment files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
