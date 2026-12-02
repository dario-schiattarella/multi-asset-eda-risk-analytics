# Multi-Asset Exploratory Data Analysis & Portfolio Risk Analytics (2005–2025)

An analytical Jupyter Notebook exploring daily return distributions, rolling multi-horizon dynamics (`1Y`, `5Y`, `10Y`), time-varying correlations, drawdowns, tail risk (`VaR` / `CVaR`), and multi-asset allocations across **S&P 500 (`^GSPC`)**, **iShares 7–10 Year Treasury Bond ETF (`IEF`)**, and **SPDR Gold Shares (`GLD`)** from January 2005 through December 2025.

## What's Inside

1. **Data Acquisition & Quality Audit (`2005–2025`):** Downloads `^GSPC`, `IEF`, and `GLD` daily closing prices (`5,283` trading days) via `yfinance` and verifies data types, duplicates, and missingness.
2. **Relative Performance & Return Transforms:** Plots rebased (`Base = 100`) wealth trajectories on a logarithmic scale and computes both discrete returns and continuously compounded log-returns.
3. **Univariate & Multi-Horizon Return Distributions:** Evaluates summary statistics, skewness, excess/tail kurtosis, histograms/KDEs, and boxplots on daily log-returns (`n = 5,282`) as well as rolling annualized horizons (`252d`, `1,260d`, `2,520d`).
4. **Correlation & Volatility Regimes:** Combines the full-sample correlation matrix (`corr(^GSPC, IEF) = -0.3019`, `corr(^GSPC, GLD) = 0.0559`) with 252-day rolling correlation and annualized volatility curves.
5. **Portfolio Risk & Allocation Comparison:** Benchmarks `60/40` (`^GSPC` / `IEF`), `60/20/20` (`^GSPC` / `IEF` / `GLD`), and lagged 63-day inverse-volatility Risk Parity using CAGR, annualized volatility, Sharpe, Sortino, Calmar, Max Drawdown, and historical `95%`/`99%` `VaR` and `CVaR`.

## Usage

1. Install dependencies: `pip install pandas numpy matplotlib seaborn yfinance`.
2. Open `multi_asset_eda_risk_analytics.ipynb` in Jupyter / JupyterLab or VS Code and run all cells sequentially.
3. Market data is fetched live from Yahoo Finance (`yfinance`); results may reflect minor upstream data revisions depending on the execution date.
