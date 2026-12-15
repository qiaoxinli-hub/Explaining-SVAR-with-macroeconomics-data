# The Macroeconomic Effects of the Federal Reserve's 2022–2023 Tightening Cycle

A reproducible Bayesian Structural Vector Autoregression (SVAR) project examining the dynamic responses of U.S. inflation, industrial production growth, unemployment, and interest rates around the Federal Reserve's 2022–2023 tightening cycle.

## Research question

How did an unexpected contractionary monetary-policy shock relate to the dynamics of key U.S. macroeconomic variables over the 2021–2024 period surrounding the Federal Reserve's 2022–2023 tightening cycle?

**Important interpretation:** The recursive Bayesian SVAR identifies responses to an unexpected, one-standard-deviation monetary-policy innovation under the stated Cholesky restrictions. It does **not** directly estimate the total causal effect of every actual rate increase implemented in 2022–2023. The observed policy path also reflects the Federal Reserve's systematic response to inflation and economic conditions.

## Repository contents

Keep the project files in the following structure so that the notebook, data, and rendered blog use consistent filenames and relative locations:

```text
Explaining-SVAR-with-macroeconomics-data/
├── README.md
├── Fed_2022_2023_Bayesian_SVAR_2021_2024_Revised.ipynb
├── requirements.txt
├── data/
│   ├── CPIAUCSL.csv
│   ├── DGS10.csv
│   ├── FEDFUNDS.csv
│   ├── INDPRO.csv
│   └── UNRATE.csv
├── index.qmd
├── frontpage.jpg
├── fig1.png
└── results/
    └── (optional rendered HTML and exported figures)
```

The names above are the expected project names. If your files currently have different names (for example, `index(4).qmd`), either rename them to the names shown here or update the corresponding references before rendering.

## Data

All five series are obtained from the Federal Reserve Bank of St. Louis FRED database:

| Model variable | FRED series | Frequency in source | Model transformation |
|---|---|---|---|
| Inflation | `CPIAUCSL` | Monthly | `1200 * diff(log(CPIAUCSL))` |
| Industrial production growth | `INDPRO` | Monthly | `1200 * diff(log(INDPRO))` |
| Unemployment | `UNRATE` | Monthly | Level |
| Federal funds rate | `FEDFUNDS` | Monthly | Level (effective federal funds rate) |
| 10-year Treasury yield | `DGS10` | Daily | Calendar-month average, then level |

The intended analysis window in the revised notebook is **January 2021–December 2024** (48 monthly observations before transformations). The CPI and industrial-production files must also contain December 2020 so that January 2021 log changes can be calculated. The daily DGS10 observations are converted to monthly averages before the five series are aligned.

### Data integrity requirements

- Keep the original FRED observation dates; do not manually shift dates to force a merge.
- Convert DGS10 to monthly frequency using a calendar-month average before joining it to the other monthly series.
- Convert FRED missing-value markers such as `.` to numeric missing values.
- Do not forward-fill or interpolate missing Treasury yields without documenting and justifying that choice.
- The notebook deliberately checks the requested window and reports missing observations. Do not replace this check with a silent `dropna()`, because doing so can change the estimation period without notice.
- If any required month is missing, correct or re-download the source CSV before estimating the model.

FRED: https://fred.stlouisfed.org/

## Environment and installation

Use Python 3.10 or later. From the repository root, create and activate a virtual environment, then install the dependencies:

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

macOS / Linux:

```bash
source .venv/bin/activate
pip install -r requirements.txt
```

The analysis uses the packages listed in `requirements.txt`, including NumPy, pandas, Matplotlib, SciPy, and statsmodels. If the notebook or Quarto rendering uses additional packages, add them to `requirements.txt` so another user can reproduce the same environment.

## Configure file paths before running

The notebook's data-loading cell must point to the five CSV files in this repository's `data/` directory. For portability, use paths relative to the notebook/repository root rather than a machine-specific absolute Windows path. For example:

```python
from pathlib import Path

DATA_DIR = Path("data")
DATA_PATHS = {
    "INDPRO": DATA_DIR / "INDPRO.csv",
    "UNRATE": DATA_DIR / "UNRATE.csv",
    "CPIAUCSL": DATA_DIR / "CPIAUCSL.csv",
    "DGS10": DATA_DIR / "DGS10.csv",
    "FEDFUNDS": DATA_DIR / "FEDFUNDS.csv",
}
```

Keep the keys in `DATA_PATHS` identical to the FRED series names used by the loader. The downstream transformation, VAR, Gibbs sampler, diagnostics, and IRF cells depend on these exact names.

## Reproduce the analysis

Run the notebook from top to bottom. Do not run later cells in isolation after changing the data, variable order, lag length, or prior settings.

1. **Imports and configuration** — load the required packages and set the random seed.
2. **Load and align data** — read the five CSV files, convert DGS10 from daily to monthly averages, and align all series on a monthly date index.
3. **Validate the sample** — verify the intended January 2021–December 2024 window and inspect missing values. The notebook should stop if the required common sample is incomplete.
4. **Transform variables** — calculate annualized monthly log changes for CPI and industrial production; retain unemployment and interest rates in levels.
5. **Descriptive analysis** — plot the five variables over 2021–2024 and mark the March 2022–July 2023 tightening phase.
6. **Estimate the reduced-form VAR** — construct the lagged design matrix using the same variable order and lag order used by every subsequent cell.
7. **Specify the Bayesian prior** — define the MNIW prior matrices and hyperparameters using the dimensions of the current VAR design matrix.
8. **Run the Gibbs sampler** — draw the coefficient matrix and innovation covariance matrix from their corresponding conditional posterior distributions.
9. **Check MCMC output** — inspect trace plots and report split-Rhat and approximate ESS for VAR coefficients and covariance parameters.
10. **Identify the monetary-policy shock** — apply the stated recursive Cholesky ordering. The fourth variable, `FedFunds`, defines the policy shock.
11. **Compute posterior IRFs** — retain and report stable posterior draws, then calculate median responses and 95% credible intervals over the specified horizon.
12. **Interpret and report** — interpret the median and credible interval together; do not describe a response as statistically clear when its credible interval includes zero.

### Model specification in the revised notebook

- Variables, in order: `Inflation`, `IP_Growth`, `Unemployment`, `FedFunds`, `Treasury10Y`.
- Baseline lag order: VAR(2).
- Estimation window: January 2021–December 2024, subject to the explicit data validation check.
- Prior: Matrix-Normal Inverse-Wishart (MNIW), with a parsimonious zero-centered, lag-decaying shrinkage specification.
- Sampler: Gibbs sampling.
- Identification: recursive Cholesky decomposition.
- Policy shock: fourth structural shock, corresponding to a positive innovation in the effective federal funds rate.
- IRF horizon: 24 months.
- Uncertainty: posterior median and 95% credible interval.

The sample is short relative to the number of VAR parameters. Bayesian shrinkage does not remove this limitation. Treat the results as conditional on the prior and identification assumptions, and assess lag, prior, and ordering sensitivity before drawing strong conclusions.

## Compatibility rules: keep all notebook sections synchronized

The notebook is a sequential workflow. If you change one of the settings below, update every dependent section rather than editing only one cell:

| Setting changed | Sections that must remain synchronized |
|---|---|
| Variable names or order | Data transformation, VAR matrix construction, prior dimensions, diagnostic labels, Cholesky shock index, IRF labels, and written interpretation |
| Research-window dates | Monthly index, required observation count, sample validation, plots, model matrix, and blog description |
| Lag order `P` | VAR lag construction, number of regressors `M = 1 + K * P`, prior matrix `B0/V0`, posterior formulas, companion matrix, and lag-sensitivity discussion |
| Prior hyperparameters | Prior definition, Gibbs conditional distributions, printed configuration, and prior-sensitivity discussion |
| Number of chains / draws / burn-in / thinning | Sampler output dimensions, diagnostic routines, trace plots, and posterior IRF aggregation |
| Shock variable or Cholesky ordering | Variable ordering, shock index, identification explanation, IRF title, and economic interpretation |
| IRF horizon | Companion-form calculation, plotting x-axis, and written description |
| Data frequency or transformations | Data loader, date alignment, variable units, stationarity checks, figure labels, and blog text |

In particular:

- `K` must equal the number of endogenous variables.
- `P` must equal the lag order used to construct `X_reg` and `Y_reg`.
- `M` must equal `1 + K * P` when the model includes one intercept and (P) lags of all (K) variables.
- `B0` and `V0` must have dimensions `(M, K)` and `(M, M)), respectively.
- The Gibbs sampler's conditional posterior formulas must use the same `X_reg`, `Y_reg`, `B0`, `V0`, `S0`, and `nu0` defined by the prior and VAR sections.
- The Cholesky shock index must be derived from `VARIABLES` (for example, `VARIABLES.index("FedFunds")`), not hard-coded independently.
- The companion matrix and IRF routine must use the same `K` and `P` as the estimated coefficient matrix.
- If a data validation check fails, do not proceed to MCMC or interpret stale outputs from a previous run.

## Blog post and rendered outputs

The Quarto source for the blog post is `index.qmd`. It should describe the same dataset, sample window, transformations, VAR lag order, prior, identification ordering, and IRF horizon as the notebook. If any model setting changes, update the corresponding statements in `index.qmd` and regenerate the figures and HTML.

For a reproducible render, install Quarto and run:

```bash
quarto render index.qmd
```

Keep figure filenames referenced in the QMD synchronized with the actual exported image files (for example, `frontpage.jpg` and `fig1.png`). Store generated figures and HTML in the repository only if they are part of the deliverable; do not commit temporary files, virtual environments, or machine-specific paths.

**Important consistency check before publication:** the supplied blog draft currently describes a January 2022–December 2024 VAR estimation sample with 36 monthly observations, while the revised notebook is configured for January 2021–December 2024 and validates a 48-month window. These are not the same specification. Choose the intended sample and update the blog and notebook together before publishing. The README describes the revised notebook's intended 2021–2024 specification; it does not claim that the current blog draft and notebook are already synchronized.

## Interpretation and limitations

- The Cholesky ordering is an identifying assumption, not a result proven by the data.
- A one-standard-deviation structural policy shock is not the same as a 25-basis-point target-rate increase or the cumulative realized rate hikes during 2022–2023.
- `FEDFUNDS` is the effective federal funds rate, not the FOMC target-range midpoint.
- The 10-year Treasury yield reflects expected future short rates, inflation expectations, and term premia.
- The short estimation window makes posterior results potentially sensitive to the prior, lag order, and identification scheme.
- A credible interval that includes zero should not be described as conclusive evidence of a nonzero response.
- IRFs alone do not estimate the total causal effect of the entire realized tightening path. Historical decomposition or external high-frequency monetary-policy surprises would be possible extensions.

## References

- Federal Reserve Bank of St. Louis, FRED: https://fred.stlouisfed.org/
- Board of Governors of the Federal Reserve System, FOMC historical materials: https://www.federalreserve.gov/monetarypolicy/openmarket.htm
- Sims, C. A. (1980). “Macroeconomics and Reality.” *Econometrica*.
- Lütkepohl, H. (2005). *New Introduction to Multiple Time Series Analysis*.

## License and academic use

This repository is intended for academic and educational use. Cite the original FRED data series and relevant methodological sources when reusing the data, code, figures, or analysis.
