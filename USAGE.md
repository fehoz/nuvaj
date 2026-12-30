# Using kuxob

This usage guide shows how to run kuxob on JSON documents, from a one-off sort audit check to a step in a CI job.

```sh
npx kuxob input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N documents |
| `--report json` | print findings as one JSON object per line |
