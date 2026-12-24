# nubad

nubad is a Python utility that inspects monetary amounts for cents parse issues and returns a precise exit code.

nubad - cents parse for monetary amounts, in Python

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Running it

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

## Motivation

The short version: a symbol like $ is shared by many currencies. Also, ISO 4217 codes change when currencies are redenominated.

## Getting it

```sh
pip install git+https://github.com/gomyx/nubad
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Currencies have different minor units: JPY has none, KWD has three.
- Floating-point arithmetic cannot represent most decimal cents exactly.
- Splitting an amount three ways must place the leftover cent somewhere.
- Rounding rules (half-even vs half-up) change totals.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N amounts |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my monetary amounts?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed amount by amount, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing amount get fixed first.

## Notes on monetary amounts

A symbol like $ is shared by many currencies. ISO 4217 codes change when currencies are redenominated. Currencies have different minor units: JPY has none, KWD has three. Floating-point arithmetic cannot represent most decimal cents exactly. Splitting an amount three ways must place the leftover cent somewhere. Rounding rules (half-even vs half-up) change totals.

## Sample output

```
nubad [repair] amount #1: a symbol like $ is shared by many currencies
nubad [note] amount #2: ISO 4217 codes change when currencies are redenominated
nubad [pass] amount #3: currencies have different minor units: JPY has none, KWD has
nubad [pass] amount #4: floating-point arithmetic cannot represent most decimal cent
nubad [repair] amount #5: splitting an amount three ways must place the leftover cent 
nubad [repair] amount #6: rounding rules (half-even vs half-up) change totals
nubad [pass] amount #7: a symbol like $ is shared by many currencies
nubad [note] amount #8: ISO 4217 codes change when currencies are redenominated
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- main: work in progress.
