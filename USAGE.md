# Using vucuz

This usage guide shows how to run vucuz on network identifiers, from a one-off bogon report check to a step in a CI job.

```sh
python -m vucuz input.net
```

Or from code:

```python
from main import run

status = run(["--strict", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N records |
