# kocap

Use kocap when you want ledger balance on monetary amounts to fail loudly in CI instead of quietly in production.

Ledger balance checks for monetary amounts (python, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Setup

```sh
pip install git+https://github.com/tahuq/kocap
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m kocap sample.money
```

From code:

```python
from main import run

code = run(["--apply", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |

## The problem

Splitting an amount three ways must place the leftover cent somewhere. That alone justifies a check. Add the fact that ISO 4217 codes change when currencies are redenominated.

## Checks

- A symbol like $ is shared by many currencies.
- Rounding rules (half-even vs half-up) change totals.
- Currencies have different minor units: JPY has none, KWD has three.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original monetary amounts?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Splitting an amount three ways must place the leftover cent somewhere. ISO 4217 codes change when currencies are redenominated. A symbol like $ is shared by many currencies. Rounding rules (half-even vs half-up) change totals. Currencies have different minor units: JPY has none, KWD has three. Floating-point arithmetic cannot represent most decimal cents exactly.

## Example run

```
[FIXABLE] kocap amount=1 splitting an amount three ways must place the leftover cent 
[FIXABLE] kocap amount=2 ISO 4217 codes change when currencies are redenominated
[OK] kocap amount=3 a symbol like $ is shared by many currencies
[FIXABLE] kocap amount=4 rounding rules (half-even vs half-up) change totals
[OK] kocap amount=5 currencies have different minor units: JPY has none, KWD has
[OK] kocap amount=6 floating-point arithmetic cannot represent most decimal cent
[FIXABLE] kocap amount=7 splitting an amount three ways must place the leftover cent 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
