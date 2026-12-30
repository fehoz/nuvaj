# Using gavef

This usage guide shows how to run gavef on log files, from a one-off field score check to a step in a CI job.

```sh
python -m gavef input.log
```

Or from code:

```python
from main import run

status = run(["--fix", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N lines |
| `--fix` | write a corrected copy next to the input |
