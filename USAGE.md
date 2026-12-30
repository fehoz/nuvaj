# Using nanub

This usage guide shows how to run nanub on JSON documents, from a one-off bigint map check to a step in a CI job.

```sh
npx nanub input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N documents |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
