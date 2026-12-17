# Using govog

This usage guide shows how to run govog on network identifiers, from a one-off ipv6 guard check to a step in a CI job.

```sh
python -m govog input.net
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
| `--max N` | stop after N records |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
