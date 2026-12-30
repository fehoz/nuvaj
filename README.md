# tutir

tutir is a small TypeScript tool for quiet map on cron schedules: it reads input, reports what it finds, and exits with a clear status code.

tutir: compact cron utility for quiet map (typescript)


## Links

- [Releases](https://github.com/fehoz/nuvaj/releases) and [wiki](https://github.com/fehoz/nuvaj/wiki)

## Why

Two details cause most bugs here. First, time zones must be explicit or the host clock decides. Second, quiet hours spanning midnight need wrap-around logic.

## Install

```sh
npm install github:fehoz/nuvaj
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx tutir input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N expressions |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- Daylight-saving transitions can skip or repeat a scheduled hour.
- @reboot and other macros are not portable across schedulers.
- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.
- Some implementations accept seconds as a sixth field and others reject it.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Limitations

It does not try to repair every malformed expression; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Time zones must be explicit or the host clock decides. Quiet hours spanning midnight need wrap-around logic. Daylight-saving transitions can skip or repeat a scheduled hour. @reboot and other macros are not portable across schedulers. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Some implementations accept seconds as a sixth field and others reject it.

## Example report

```
tutir: expression 1: fix - time zones must be explicit or the host clock decides
tutir: expression 2: fix - quiet hours spanning midnight need wrap-around logic
tutir: expression 3: fix - daylight-saving transitions can skip or repeat a scheduled h
tutir: expression 4: warn - @reboot and other macros are not portable across schedulers
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
