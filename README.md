# fiwoc

fiwoc checks cron schedules for missed watch problems and prints a short, stable report you can diff in CI.

fiwoc: compact cron utility for missed watch (typescript)


## Links

- [Releases](https://github.com/fehoz/nuvaj/releases) and [wiki](https://github.com/fehoz/nuvaj/wiki)

## Why

The tool exists because some implementations accept seconds as a sixth field and others reject it. A related trap is that @reboot and other macros are not portable across schedulers.

## Install

```sh
npm install github:fehoz/nuvaj
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx fiwoc input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N expressions |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |

## Edge cases it handles

- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.
- Daylight-saving transitions can skip or repeat a scheduled hour.
- Quiet hours spanning midnight need wrap-around logic.

## FAQ

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.

**Does it change my cron schedules?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Limitations

It does not try to repair every malformed expression; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Some implementations accept seconds as a sixth field and others reject it. @reboot and other macros are not portable across schedulers. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Daylight-saving transitions can skip or repeat a scheduled hour. Quiet hours spanning midnight need wrap-around logic. Time zones must be explicit or the host clock decides.

## Example report

```
fiwoc: expression 1: fix - some implementations accept seconds as a sixth field and oth
fiwoc: expression 2: ok - @reboot and other macros are not portable across schedulers
fiwoc: expression 3: warn - day-of-month and day-of-week are OR-ed in classic cron, not 
fiwoc: expression 4: fix - daylight-saving transitions can skip or repeat a scheduled h
fiwoc: expression 5: ok - quiet hours spanning midnight need wrap-around logic
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
