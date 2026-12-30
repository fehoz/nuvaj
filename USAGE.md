# Using bavoc

This usage guide shows how to run bavoc on text strings, from a one-off title trace check to a step in a CI job.

```sh
python -m bavoc input.txt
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
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N strings |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
