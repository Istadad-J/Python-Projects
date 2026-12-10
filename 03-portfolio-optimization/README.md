# Two-Asset Portfolio Optimization: Tangency Portfolio vs. Correlation

**Question:** How should an investor split money between Intel and National Instruments, and how does that answer change with the correlation between them?

**[View the notebook (code, results and charts) →](two-asset-tangency-portfolio.ipynb)**

*Team project (4 members).*

## What I did
- **Analysis:** Calculated annual returns, expected returns, volatilities and the correlation matrix from 10 years of prices (2012–2021).
- **Modeling:** Built a vectorized grid of 10,001 portfolio weights × 500 correlation values. Computed portfolio volatility and Sharpe ratio (capital allocation line slope) for every combination, using a 4.58% risk-free rate.
- **Optimization:** Found the tangency (maximum Sharpe ratio) portfolio at each correlation level, with no short selling.
- **Visualization:** Plotted the optimal weights against correlation.

## Key findings
- Intel offered a higher expected return (15.4% vs 9.3%) at higher volatility (18.3% vs 13.7%).
- As correlation rises, diversification benefits shrink and the optimal weight shifts toward Intel. Above a correlation of about 0.58, the tangency portfolio is 100% Intel.

![Tangency portfolio weights vs correlation](images/tangency-weights-vs-correlation.png)

**Tools:** Python, NumPy, Matplotlib · **Course:** Computational Finance
