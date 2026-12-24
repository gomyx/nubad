# nubad guide

nubad is a Python utility that inspects monetary amounts for cents parse issues and returns a precise exit code.

```sh
python -m nubad sample.money
```

From code:

```python
from main import run

code = run(["--write", "sample.money"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N amounts |
