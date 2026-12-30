# Using lazog

This usage guide shows how to run lazog on text strings, from a one-off unicode watch check to a step in a CI job.

```sh
python -m lazog input.txt
```

Or from code:

```python
from main import run

status = run(["--report", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N strings |
| `--quiet` | print nothing, only set the exit code |
