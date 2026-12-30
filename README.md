# sidog

sidog is a small TypeScript tool for sched trace on cron schedules: it reads input, reports what it finds, and exits with a clear status code.

sidog: compact cron utility for sched trace (typescript)


## Links

- [Releases](https://github.com/fehoz/nuvaj/releases) and [wiki](https://github.com/fehoz/nuvaj/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: day-of-month and day-of-week are OR-ed in classic cron, not AND-ed, and time zones must be explicit or the host clock decides.

## Install

```sh
npm install github:fehoz/nuvaj
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx sidog input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- Daylight-saving transitions can skip or repeat a scheduled hour.
- @reboot and other macros are not portable across schedulers.
- Quiet hours spanning midnight need wrap-around logic.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Time zones must be explicit or the host clock decides. Daylight-saving transitions can skip or repeat a scheduled hour. @reboot and other macros are not portable across schedulers. Quiet hours spanning midnight need wrap-around logic. Some implementations accept seconds as a sixth field and others reject it.

## Example report

```
sidog: expression 1: warn - day-of-month and day-of-week are OR-ed in classic cron, not 
sidog: expression 2: ok - time zones must be explicit or the host clock decides
sidog: expression 3: fix - daylight-saving transitions can skip or repeat a scheduled h
sidog: expression 4: warn - @reboot and other macros are not portable across schedulers
sidog: expression 5: ok - quiet hours spanning midnight need wrap-around logic
sidog: expression 6: ok - some implementations accept seconds as a sixth field and oth
sidog: expression 7: fix - day-of-month and day-of-week are OR-ed in classic cron, not 
sidog: expression 8: fix - time zones must be explicit or the host clock decides
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
