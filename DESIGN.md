# How nubad is built

Covers cents parse for monetary amounts. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Rounding rules (half-even vs half-up) change totals, so this case is handled explicitly.
