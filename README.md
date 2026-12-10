# Quantitative Finance in Python

**Istadad Jamshaid** · MS in Finance, Johns Hopkins University

Applied work in empirical asset pricing, corporate financial analysis, fixed income and financial econometrics, from graduate courses in Computational Finance and Nonlinear Econometrics. Each project goes from raw financial data or a model specification to an estimate, a finding that bears on an investment or financing decision, and a chart.

Each project below links to a one-page summary of the question, approach and key findings, with the full Jupyter notebook (code, results and charts) in the same folder.

## Themes

- **Empirical asset pricing & portfolio construction:** merging 870K+ CRSP and Compustat records to form book-to-market portfolios and backtest value against growth; mean-variance optimization of the tangency portfolio. *(Projects 1, 3)*
- **Corporate financial analysis:** growth, profitability and R&D intensity across 28 years of NVIDIA financial statements. *(Project 2)*
- **Fixed income & interest-rate risk:** mortgage amortization, the economics of discount points, and how leverage transmits rate shocks to a mortgage REIT's equity. *(Projects 4, 8)*
- **Financial econometrics:** volatility modeling with GARCH-in-mean, GMM estimation of nonlinear models, and maximum likelihood with robust inference. *(Projects 5, 6, 7)*
- **Financial data handling:** cleaning, merging and visualizing Compustat, CRSP and FRED data. *(Projects 1, 2, 9)*

## Projects

| # | Project | What it shows |
|---|---|---|
| 1 | [Value vs. Growth Portfolio Backtest](01-value-vs-growth-backtest/) | Cleaned and merged 870K+ Compustat and CRSP records, built B/M-sorted portfolios and backtested 2013–2021 returns |
| 2 | [NVIDIA Financial Statement Analysis](02-nvidia-financial-analysis/) | Sales growth, gross profit and R&D intensity over 28 years; ETF return conversion |
| 3 | [Two-Asset Portfolio Optimization](03-portfolio-optimization/) | Vectorized search across 5M weight–correlation combinations for the tangency portfolio |
| 4 | [Mortgage Amortization & Discount Points](04-mortgage-analysis/) | Month-by-month amortization schedule and a present-value test of buying points |
| 5 | [GARCH(1,1)-M Volatility Model](05-garch-m-volatility-model/) | Custom maximum-likelihood GARCH-in-mean model of S&P 500 volatility |
| 6 | [GMM Nonlinear Wage Equation](06-gmm-nonlinear-wage-model/) | Generalized Method of Moments with robust standard errors and Wald tests |
| 7 | [Maximum Likelihood Estimation](07-maximum-likelihood-estimation/) | Hand-coded MLE with OPG and Hessian standard errors on simulated data |
| 8 | [Mortgage REIT Leverage Scenarios](08-mreit-leverage-scenarios/) | Leverage and ROE scenario analysis across interest-rate paths |
| 9 | [US Inflation Data Visualization](09-inflation-data-visualization/) | Importing and charting FRED CPI data |

## Skills by project

| Skill | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Data cleaning | ● | ● |   |   | ● |   |   |   | ● |
| Merging & synthesis | ● |   |   |   |   |   |   |   |   |
| Financial analysis | ● | ● | ● | ● |   |   |   | ● |   |
| Data visualization | ● | ● | ● | ● | ● |   |   |   | ● |
| Nonlinear & statistical modeling |   |   | ● |   | ● | ● | ● |   |   |

**Tools:** Python · pandas · NumPy · SciPy · statsmodels · Matplotlib · Jupyter
