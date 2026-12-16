# Using rojug-date-local

This usage guide shows how to run rojug-date-local on TOML files, from a one-off date local check to a step in a CI job.

```sh
python -m rojug-date-local sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N tables |
| `-` | read from stdin |
