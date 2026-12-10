# Value vs. Growth Portfolio Backtest (2013–2021)

**Question:** Did value stocks outperform growth stocks over 2013–2021, and how stable were those classifications?

**[View the notebook (code, results and charts) →](value-vs-growth-backtest.ipynb)**

## What I did
- **Data cleaning:** Loaded and filtered 54,905 Compustat firm-years and 822,064 CRSP stock-months. Kept US common shares on major exchanges, converted text returns to numbers, and dropped records missing price, shares or returns.
- **Data synthesis:** Merged the accounting and market datasets on PERMNO, then calculated book equity, market equity and the book-to-market (B/M) ratio for every firm.
- **Analysis:** Sorted firms at year-end 2012 into value (top B/M quartile) and growth (bottom quartile) portfolios. Tracked equal-weighted monthly returns from 2013 to 2021 and built a 2012 → 2021 transition matrix.
- **Visualization:** Plotted cumulative returns for both portfolios.

## Key findings
- $1 invested in the value portfolio grew to **$4.26**, against **$3.39** for growth.
- The largest value stocks in 2012 were banks and insurers (JPMorgan, Bank of America, Citigroup). The largest growth stocks were tech, consumer and pharma names (IBM, Coca-Cola, Amazon).
- Of the 658 value firms in 2012, 211 were still value firms in 2021. Growth classifications were even less stable: only 183 of 658 growth firms remained growth firms, showing why portfolios need rebalancing.

![Cumulative returns: value vs growth](images/cumulative-returns.png)

**Tools:** Python, pandas, NumPy, Matplotlib · **Data:** Compustat, CRSP · **Course:** Computational Finance
