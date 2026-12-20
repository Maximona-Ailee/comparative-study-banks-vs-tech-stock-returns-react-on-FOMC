# How Bank and Technology Stock Returns React to Federal Reserve Interest Rate Surprises

A two-stage event study of how US bank and technology stock returns respond to unexpected Federal Reserve rate decisions, 1994–2025. Group project for *Quantitative Methods in Finance*, Aalborg University, autumn 2026.

> **Main finding.** After a 10 basis point hawkish surprise, both banks and technology fall by about 1.5% over the two days around the announcement. Technology does not fall more than banks. Both results hold in every robustness check.

## Research question and hypotheses

**How do bank and technology stock returns respond differently to unexpected Fed rate decisions, in size and direction?**

| | Hypothesis | Test | Result (CER, 255 scheduled meetings) |
|---|---|---|---|
| H1 | Technology returns fall after a hawkish surprise | slope < 0, one-sided | Supported: −1.46% per 10 bp (p = 0.0002) |
| H2 | Bank returns react; direction left open | slope ≠ 0, two-sided | Supported: −1.52% per 10 bp (p = 0.001) |
| H3 | Technology falls more than banks | slope of Tech − Banks < 0, one-sided | Not supported: +0.05 (p = 0.56) |

## Method in brief

1. **Stage 1 (abnormal returns).** For each of 273 FOMC announcements and five portfolios (Banks, Software, Hardware, Chips, and Tech = their equal-weighted average), estimate the Fama-French three-factor model on trading days −250 to −30. Compute the cumulative excess return (CER, the total reaction) and the cumulative abnormal return (CAR, the reaction beyond market, size and value) over days −1 to 0.
2. **Stage 2 (tests).** On the 255 scheduled meetings, regress CER (main measure) and CAR (second measure) on 10 × the surprise, separately for Banks, Tech and Tech − Banks. Standard errors follow the course rule: White test, then Breusch-Godfrey with 4 lags, using HC or HAC (Newey-West) when they reject.
3. **Checks.** ADF, RESET, Jarque-Bera, a general model with NBER recession terms, and one robustness table (other windows, statement-only surprise, all 273 announcements, other technology definitions, and a pre-event placebo).

## Repository structure

```
data/
├── raw/                  original downloads (never edited)
│   ├── 49_Industry_Portfolios_Daily.csv     Kenneth French, daily industry returns
│   ├── 49_Industry_Portfolios.csv           Kenneth French, monthly (firm counts, EDA only)
│   ├── F-F_Research_Data_Factors_daily.csv  Fama-French three factors, daily
│   ├── USMPD.xlsx                           announcement dates, times, unscheduled flag
│   └── monetory.surprises/mps.csv           monetary policy surprise (ME, STMT)
├── clean.ipynb           1. cleaning  -> clean/returns_daily.csv, clean/events.csv
├── eda.ipynb             2. exploratory analysis -> figures/fig1..fig6, fig_b*
├── stage1.ipynb          3. Stage 1   -> results/stage1_*.csv, figures/fig_s1_*
├── stage2.ipynb          4. Stage 2   -> results/stage2_*.csv, figures/fig_s2_*
├── clean/                cleaned data (made by clean.ipynb)
├── results/              all result tables (made by stage1 and stage2)
└── figures/              all figures
```

## How to run

Full step-by-step instructions for beginners are in **INSTRUCTIONS.txt** . In short:

```bash
pip install -r requirements.txt
cd data
# then run, in this order, every cell from top to bottom:
#   clean.ipynb -> eda.ipynb -> stage1.ipynb -> stage2.ipynb
```

All notebooks use paths relative to the `data/` folder, so open that folder (or the repository) in VS Code or Jupyter and run each notebook from top to bottom. `eda.ipynb` is not needed for the results; Stage 1 reads only the files in `clean/`.

**Tested:** running the four notebooks from an empty `clean/`, `results/` and `figures/` reproduces the committed result files exactly (Python 3.13; pandas 3.0, NumPy 2.5, statsmodels 0.15, SciPy 1.18, Matplotlib 3.11).

## Where each result comes from

| Output | Made by | Used for |
|---|---|---|
| `results/stage1_wide.csv` | stage1.ipynb | input to Stage 2 (one row per announcement) |
| `results/stage1_summary_main.csv` | stage1.ipynb | descriptive table (255 meetings) |
| `results/stage2_main.csv` | stage2.ipynb | main results, H1–H3 |
| `results/stage2_diagnostics.csv` | stage2.ipynb | White, Breusch-Godfrey, RESET, Jarque-Bera |
| `results/stage2_gets.csv` | stage2.ipynb | general model with NBER terms |
| `results/stage2_robustness.csv` | stage2.ipynb | robustness table |
| `results/stage2_adf.csv` | stage2.ipynb | stationarity tests |
| `figures/fig_s2_scatter_cer.png`, `fig_s2_slopes.png` | stage2.ipynb | main figures |
| `figures/fig_s2_residuals.png` | stage2.ipynb | appendix: why HAC standard errors |

## Data sources

- Kenneth R. French Data Library: 49 industry portfolios and Fama-French three factors. https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html
- Monetary policy surprises and event database: Acosta, Ajello, Bauer, Loria and Miranda-Agrippino (2026), Federal Reserve Bank of San Francisco Working Paper 2025-30. https://www.frbsf.org/wp-content/uploads/wp2025-30.pdf
- National Bureau of Economic Research. (n.d.). US business cycle expansions and contractions. Retrieved December 17, 2026, from https://www.nber.org/research/data/us-business-cycle-expansions-and-contractions

The data belong to their providers and are included only so the code runs; cite the sources above if you use them.

## Disclaimer
This project is only for educational and research purpose only. It does not constitute financial or investment advice, nor does it recommend buying, selling, or trading any financial assets. Do not use its output as the basis for real
-world investment decision.

## License
All rights reserved. This is an educational project, shared only for examination.
The data files come from third-party sources (Kenneth French Data Library, the
SF Fed US Monetary Policy Event-Study Database, NBER) and remain under the terms
of those sources.
