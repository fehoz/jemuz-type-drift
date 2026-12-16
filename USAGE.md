# Using jemuz-type-drift

This usage guide shows how to run jemuz-type-drift on CSV files, from a one-off type drift check to a step in a CI job.

```sh
python -m jemuz-type-drift input.csv
```

Or from code:

```python
from main import run

status = run(["--strict", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N rows |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
