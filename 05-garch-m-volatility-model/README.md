# GARCH(1,1)-M Volatility Model of S&P 500 Returns

**Question:** How persistent is stock market volatility, and do investors earn a premium for bearing it?

**[View the notebook (code, results and charts) →](garch-m-sp500-volatility.ipynb)**

*Team project (2 members).*

## What I did
- **Data preparation:** Converted 6,815 daily S&P 500 index levels (1980–2006) into continuously compounded returns.
- **Nonlinear modeling:** Wrote the GARCH-in-mean log-likelihood from scratch and estimated it by numerical optimization.
- **Inference:** Derived recursive analytical gradients of the conditional variance to compute outer-product-of-gradient (OPG) standard errors, then tested hypotheses about the risk premium.
- **Visualization:** Plotted daily returns and the estimated conditional variance over time.

## Key findings
- Volatility is highly persistent: the GARCH coefficient is 0.92 and the ARCH coefficient is 0.07, both strongly significant.
- The risk-premium coefficient (β = 6.07) is significant, and statistically indistinguishable from 6 (p = 0.95).
- The conditional variance spikes during the 1987 crash and stays elevated around 1998–2002, consistent with volatility clustering.

**Tools:** Python, NumPy, SciPy, pandas, Matplotlib · **Course:** Nonlinear Econometrics
