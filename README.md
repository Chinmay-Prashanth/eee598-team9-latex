# EEE 598 Team 9 — LaTeX package

LaTeX versions of the project's final presentation and a new IEEE-style report, built from the same
verified numbers as the PowerPoint deck.

## Contents

- `slides/presentation.tex` — beamer deck mirroring the 20 main slides of `EEE598_Team_9_v2.pptx`
  (ASU maroon/gold theme). Backup slides are not reproduced here; see the original `.pptx` for the full
  57-slide deck (20 main + 36 backups + thank-you).
- `slides/presentation.pdf` — compiled, 21 pages.
- `report/report.tex` — new IEEE-conference-format paper ("Can RL Improve Behaviour Cloning for Precision
  Manipulation? A Pipeline Study in Simulation and on Real Hardware"), `report/references.bib`.
- `report/report.pdf` — compiled, 3 pages.

Every number in both documents traces to `results/master_results.csv` / `results/master_results.md` /
`results/SLIDE_MAP.md` in the main project; nothing here was invented or independently rounded.

## Rebuilding

Requires a TeX distribution with `beamer` and `IEEEtran` (MiKTeX or TeX Live; both classes are on CTAN).

```
cd slides && pdflatex presentation.tex && pdflatex presentation.tex
cd ../report && pdflatex report.tex && bibtex report && pdflatex report.tex && pdflatex report.tex
```

## Relation to the original deck

This mirrors `EEE598_Team_9_v2.pptx` (the restructured, pipeline-framed final deck: one research question,
one six-stage pipeline, tested in sim connector-insertion and real two-arm nut-unscrewing settings). The
`.pptx` remains the primary deliverable for the in-class presentation; this package exists as a LaTeX-native
alternative and as the basis for the written report.
