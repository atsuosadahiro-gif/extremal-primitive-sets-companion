# Extremal primitive sets with additive relations and no doublings

Atsuo Sadahiro · [ORCID](https://orcid.org/0009-0007-0245-0426) · Version 1.0.0

[Hexagon preprint](https://hexagonmath.org/2612.06973v1). The source files match the submitted archive (SHA-256 `90a4b667a508f5771e5e72c8b8461c9620f2532f4e19573aa5ecfc49355721aa`). Build with two passes of `pdflatex -no-shell-escape -halt-on-error main.tex`.

## Reproduction

Run `sha256sum -c SHA256SUMS` in the extracted companion directory. The numerical checks use the Python standard library and were tested with CPython 3.12.16.

Run the following from the extracted folder with Python assertions enabled.

```sh
python3 verify.py > actual.log
cmp actual.log verify.log
python3 crosscheck.py > actual.csv
cmp actual.csv sets.csv
```

The first script checks finite cases and local Gram restrictions using exact arithmetic. The second enumerates small sets with a different rank calculation. See Appendix A for the scope of the calculations.

## Scope and attribution

These finite checks do not independently establish the general proofs. ChatGPT contributed extensively to the manuscript, mathematical arguments and verification code. The manuscript contains the disclosure.

© 2026 Atsuo Sadahiro. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit the author, link the license and indicate changes.
