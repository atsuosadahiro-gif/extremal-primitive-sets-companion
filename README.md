# Extremal primitive sets with additive relations and no doublings

Atsuo Sadahiro · [ORCID](https://orcid.org/0009-0007-0245-0426) · UNIT P2 · Verification package v2.0.0 · 27 December 2026

[Hexagon 2612.06973v2](https://hexagonmath.org/2612.06973v2) · [Previous release](https://github.com/atsuosadahiro-gif/extremal-primitive-sets-companion/releases/tag/v1.0.0)

Corrected the path estimate for three or more rows and clarified the equality case. Added sharp uniform bounds and a separate proof in Appendix B. The exact maximum and its unique attaining set are unchanged.

The three revised papers are available at [P2 v2](https://hexagonmath.org/2612.06973v2) · [P3 v2](https://hexagonmath.org/2612.07011v2) · [P4 v2](https://hexagonmath.org/2612.07059v2). The submitted main.tex and ancillary script are unchanged, including references to earlier editions. The replay uses an identical copy of the ancillary script at `uniform.py`.

## Reproduction

Use Python 3.9 or later, standard library only. Run `python3 replay.py` in this directory. The script checks the manifest and runs the four calculation scripts in a temporary directory without reference data. It compares the outputs with the archived logs, the 27 small sets and all seven tables. Tested with Python 3.12.16. The working directory needs no network access.

- verify.py checks the original enumeration and Gram restrictions, including the revised threshold comparisons.
- crosscheck.py omits a different column and uses arithmetic modulo 101. Every relevant minor is smaller than 101 in absolute value.
- independent.py checks the local cases by integer elimination on bordered Gram matrices and exact threshold comparisons. It shares the mathematical case selection with the main proof.
- uniform.py independently enumerates the small sets for Appendix B and generates the seven CSV files in results. The size column in Top.csv counts rows. Orders in the paper are one less than cardinalities.

Build main.tex twice with pdflatex -no-shell-escape -halt-on-error main.tex in a standard TeX Live installation including Latin Modern and microtype. No external bibliography or artwork is required. Byte identity of rebuilt PDFs is not expected. The checks cover finite calculations. General inductions remain mathematical arguments. No formal verification or external review is claimed.

ChatGPT contributed substantially to the manuscript, proofs and code. © 2026 Atsuo Sadahiro. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit the author, link the license and indicate changes.
