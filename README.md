# How Bank and Technology Stock Returns React to Federal Reserve Interest Rate Surprises

A two-stage event study of how US bank and technology stock returns respond to unexpected Federal Reserve rate decisions, 1994–2025. Group project for *Quantitative Methods in Finance*, Aalborg University, autumn 2026.

> **Main finding.** After a 10 basis point hawkish surprise, both banks and technology fall by about 1.5% over the two days around the announcement. Technology does not fall more than banks. Both falls hold in every robustness check that uses the total return (CER).

## Research question and hypotheses

**How do bank and technology stock returns respond differently to unexpected Fed rate decisions, in size and direction?**

| | Hypothesis | Test | Result (CER, 255 scheduled meetings) |
|---|---|---|---|
| H1 | Technology returns fall after a hawkish surprise | slope < 0, one-sided | Supported. −1.46% per 10 bp (p = 0.0002) |
| H2 | Bank returns react, direction left open | slope ≠ 0, two-sided | Supported. −1.52% per 10 bp (p = 0.0010) |
| H3 | Technology falls more than banks | slope of Tech − Banks < 0, one-sided | Not supported. +0.05 (p = 0.56) |

## Method in brief

1. **Stage 1 (normal and abnormal returns).** For each of 273 FOMC announcements and five portfolios (Banks, Software, Hardware, Chips, and Tech = their equal-weighted average), the Fama-French three-factor model is estimated on trading days −250 to −30. Over days −1 to 0 we compute the cumulative excess return (CER, the total reaction) and the cumulative abnormal return (CAR, the reaction beyond market, size and value).
2. **Stage 2 (tests).** On the 255 scheduled meetings, CER (main measure) and CAR (second measure) are regressed on 10 × the surprise, separately for Banks, Tech and Tech − Banks. Standard errors follow the course rule. White test, then Breusch-Godfrey with 4 lags, with HC or HAC (Newey-West) standard errors when they reject.
3. **Checks.** ADF, RESET and Jarque-Bera, a general model with NBER recession terms (general-to-specific), a sensitivity check on the recession level term, and one robustness table (other windows, statement-only surprise, all 273 announcements, other technology definitions, and a pre-event placebo).

## Repository structure

```
data/
├── raw/                    original downloads (never edited)
│   ├── 49_Industry_Portfolios_Daily.csv     Kenneth French, daily industry returns
│   ├── 49_Industry_Portfolios.csv           Kenneth French, monthly (firm counts, EDA only)
│   ├── F-F_Research_Data_Factors_daily.csv  Fama-French three factors, daily
│   ├── Siccodes49.txt                       industry definitions (SIC codes)
│   ├── USMPD.xlsx                           announcement dates, times, unscheduled flag
│   └── monetory.surprises/mps.csv           monetary policy surprise (ME, STMT)
├── clean.ipynb             1. cleaning              -> clean/
├── eda.ipynb               2. exploratory analysis  -> figures/fig1, fig3-fig6, fig_b*
├── stage1.ipynb            3. Stage 1               -> results/stage1_*.csv, figures/fig_s1_*
├── stage2.ipynb            4. Stage 2               -> results/stage2_*.csv, figures/fig_s2_*, tables/
├── clean/                  cleaned data (made by clean.ipynb)
├── results/                all result files as CSV (made by stage1 and stage2)
├── tables/                 LaTeX tables for the report (made by stage2, cell S9)
└── figures/                all figures (PNG)
```

## How to run

Full step-by-step instructions for beginners are in **INSTRUCTIONS.txt**. In short

```bash
pip install -r requirements.txt
cd data
# then run, in this order, every cell from top to bottom
#   clean.ipynb -> eda.ipynb -> stage1.ipynb -> stage2.ipynb
```

All notebooks use paths relative to the `data/` folder, so open that folder (or the repository) in VS Code or Jupyter and run each notebook from top to bottom. `eda.ipynb` is not needed for the results. Stage 1 reads only the files in `clean/`.

**Tested.** Running the four notebooks from empty `clean/`, `results/`, `figures/` and `tables/` folders reproduces every committed result file and LaTeX table exactly (Python 3.13, pandas 3.0, NumPy 2.5, statsmodels 0.15, SciPy 1.18, Matplotlib 3.11). Figures can differ by a few pixels in size because of fonts on different computers. Their content is the same.

## Where each result comes from

### Results (`results/`)

| File | Made by | Content |
|---|---|---|
| `stage1_long.csv` | stage1.ipynb | CAR and CER for every announcement and portfolio (273 × 5 rows) |
| `stage1_wide.csv` | stage1.ipynb | input to Stage 2, one row per announcement |
| `stage1_summary_main.csv` | stage1.ipynb | descriptive statistics, 255 scheduled meetings |
| `stage2_adf.csv` | stage2.ipynb, S2 | stationarity tests of the Stage 2 series |
| `stage2_main.csv` | stage2.ipynb, S4 | main results, H1–H3 (CER and CAR) |
| `stage2_diagnostics.csv` | stage2.ipynb, S5 | White, Breusch-Godfrey, RESET, Jarque-Bera |
| `stage2_gets.csv` | stage2.ipynb, S6 | general model with the NBER recession terms |
| `stage2_gets_c_only.csv` | stage2.ipynb, S6b | Tech − Banks with the recession level term only (where GETS ends for CER) |
| `stage2_gets_c_no2009.csv` | stage2.ipynb, S6b | sensitivity check on the level term without the meetings of 28 Jan and 18 Mar 2009 |
| `stage2_robustness.csv` | stage2.ipynb, S7 | robustness table and pre-event placebo |

### LaTeX tables (`tables/`, made by stage2.ipynb, S9)

| File | Table in the report |
|---|---|
| `tab_descriptives.tex` | descriptive statistics of CER and CAR |
| `tab_main.tex` | main results |
| `tab_diagnostics.tex` | diagnostic tests |
| `tab_gets.tex` | general model with the recession indicator |
| `tab_gets_conly.tex` | Tech − Banks with the recession level term only |
| `tab_robustness.tex` | robustness checks |
| `tab_adf.tex` | ADF tests (appendix) |

### Figures (`figures/`)

| File | Made by | Content |
|---|---|---|
| `fig1_timeline.png` | eda.ipynb | the surprise at every announcement |
| `fig3_scatter.png` | eda.ipynb | day-0 excess return against the surprise |
| `fig4_around_day0.png` | eda.ipynb | average cumulative return around day 0, hawkish and dovish |
| `fig5_boxplot.png` | eda.ipynb | day-0 returns, hawkish and dovish |
| `fig6_rolling_vol.png` | eda.ipynb | 60-day rolling volatility |
| `fig_b1` to `fig_b6` | eda.ipynb | return histograms, ACF, surprise histogram, largest surprises, correlations, factor loadings, firm counts |
| `fig_s1_car_cer_scatter.png` | stage1.ipynb | CAR and CER against the surprise (descriptive) |
| `fig_s2_scatter_cer.png` | stage2.ipynb | CER against the surprise with fitted lines |
| `fig_s2_slopes.png` | stage2.ipynb | all slopes with 95% intervals |
| `fig_s2_residuals.png` | stage2.ipynb | residuals by date, why HAC standard errors are used |

## Data sources

- Kenneth R. French Data Library. 49 industry portfolios and Fama-French three factors. https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html
- Monetary policy surprises and event database. Acosta, Ajello, Bauer, Loria and Miranda-Agrippino (2026), Federal Reserve Bank of San Francisco Working Paper 2025-30. https://www.frbsf.org/wp-content/uploads/wp2025-30.pdf
- National Bureau of Economic Research. (n.d.). US business cycle expansions and contractions. Retrieved December 17, 2026, from https://www.nber.org/research/data/us-business-cycle-expansions-and-contractions

The data belong to their providers and are included only so the code runs. Cite the sources above if you use them.

## Disclaimer

This project is for educational and research purposes only. It does not constitute financial or investment advice, nor does it recommend buying, selling or trading any financial assets. Do not use its output as the basis for real-world investment decisions.

## License

All rights reserved. This is an educational project, shared only for examination. The data files come from third-party sources (Kenneth French Data Library, the SF Fed US Monetary Policy Event-Study Database, NBER) and remain under the terms of those sources.