# jirud

jirud is a small TypeScript tool for secret audit on environment files: it reads input, reports what it finds, and exits with a clear status code.

jirud: compact env utility for secret audit (typescript)


## Links

- [Releases](https://github.com/fehoz/nuvaj/releases) and [wiki](https://github.com/fehoz/nuvaj/wiki)

## Why

The tool exists because export prefixes are accepted by some loaders and not others. A related trap is that secrets end up in .env files that get committed.

## Usage

```sh
npx jirud input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Duplicate keys silently override earlier ones.
- Variable expansion like ${VAR} is loader-specific.
- Multi-line values need quotes and are often mishandled.
- .env files have no single standard for quoting or escaping.

## Install

```sh
npm install github:fehoz/nuvaj
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N variables |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Export prefixes are accepted by some loaders and not others. Secrets end up in .env files that get committed. Duplicate keys silently override earlier ones. Variable expansion like ${VAR} is loader-specific. Multi-line values need quotes and are often mishandled. .env files have no single standard for quoting or escaping.

## Example report

```
jirud: variable 1: ok - export prefixes are accepted by some loaders and not others
jirud: variable 2: fix - secrets end up in .env files that get committed
jirud: variable 3: ok - duplicate keys silently override earlier ones
jirud: variable 4: fix - variable expansion like ${VAR} is loader-specific
jirud: variable 5: ok - multi-line values need quotes and are often mishandled
jirud: variable 6: fix - .env files have no single standard for quoting or escaping
jirud: variable 7: warn - export prefixes are accepted by some loaders and not others
jirud: variable 8: fix - secrets end up in .env files that get committed
jirud: variable 9: fix - duplicate keys silently override earlier ones
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
