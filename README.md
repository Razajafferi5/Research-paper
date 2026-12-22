# Shortcut-Aware Audio-Visual Deepfake Detection — LaTeX source

IEEE conference paper (IEEEtran, two-column, 9 pages) for the course research project
*Deepfake Detection Using Multimodal Deep Learning Techniques*.

**Authors:** Syed Raza Abbas (F2023332070), Mobeen Munir Sharif (F2023332003)
Department of Data Science, University of Management and Technology, Lahore, Pakistan

## Contents

```
paper_src/
├── main.tex        # complete paper: text, tables, TikZ architecture figure, references
├── README.md       # this file
└── figs/           # figures (all generated from the experiment outputs)
```

| Figure file | Used as | Content |
|---|---|---|
| `enc.png` | Fig. 2 | Video codec, audio codec and sample rate by category |
| `probe.png` | Fig. 3 | ROC curves of the metadata-only shortcut probe |
| `metrics.png` | Fig. 4 | Test metrics of baselines and SAFE-AV |
| `forest.png` | Fig. 5 | Paired bootstrap AUC differences |
| `permanip.png` | Fig. 6 | AUC per manipulation type |
| `cms.png` | Fig. 7 | Binary confusion matrices |
| `attr.png` | Fig. 8 | Four-class attribution confusion matrix |
| `gap.png` | Fig. 9 | Raw vs. controlled test AUC (shortcut inflation) |
| `roc.png`, `curves.png`, `silence.png` | not used | Spare figures (test ROC, validation curves, leading silence) if needed |

Fig. 1 (SAFE-AV architecture) is drawn in TikZ inside `main.tex`, so it has no image file.

## Compiling

**Overleaf (easiest):** New Project → Upload Project → select the zip. Overleaf compiles it as is
with pdfLaTeX.

**Locally:** needs a TeX distribution with the `IEEEtran` class (included in TeX Live and MiKTeX).

```bash
pdflatex main.tex
pdflatex main.tex   # second run resolves figure, table and citation numbers
```

References are written directly in `main.tex` (`thebibliography`), so BibTeX is not needed.

Packages used: `IEEEtran`, `cite`, `amsmath`, `graphicx`, `booktabs`, `multirow`, `array`,
`xcolor`, `tikz`, `hyperref`, `url`.

## Where the numbers come from

Every result in the paper was produced by the SAFE-AV pipeline run on Google Colab (T4 GPU) and
the analysis script `analyze_results.py`; nothing was entered by hand.

| Paper content | Source file |
|---|---|
| Dataset counts, encoding and silence findings | `fakeavceleb_audit` (`files.csv`, `summary.json`), `eda/eda_summary.json` |
| Splits (Table II) | `index/index_report.json` |
| Shortcut probe (Table III, Fig. 3) | `shortcut_probe/shortcut_probe_results.csv` |
| Main results (Table IV) | `analysis/metrics_summary.csv` |
| Significance tests (Table V) | `analysis/paired_bootstrap.csv` |
| Per-manipulation AUC (Table VI) | `analysis/per_manipulation_auc.csv` |
| Attribution (Table VII) | `analysis/attribution_per_class.csv` |
| Shortcut inflation | `analysis/shortcut_gap.csv`, `results/shortcut_cross_condition.csv` |
| HPO setting | `results/hpo/best_hparams.json` |

## Editing notes

- Authors and affiliations: the `\author{...}` block at the top of `main.tex`.
- The macro `\pmv{mean}{std}` prints values as *mean ± std* in the tables.
- Before submission, replace the "available from the authors on request" sentence in
  *Data and Code Availability* with a public repository link.
- FakeAVCeleb is licensed for research use only; do not include any of its videos or frames
  in the paper or supplementary material.

## Open items before submission

- Confirm the format with the course instructor (the original brief asked for a ~1,000-word report).
- AVoiD-DF (P5) results are not quoted because they could not be verified.
- No cross-dataset (LAV-DF) evaluation; only 98 real test videos; one fixed identity split.
