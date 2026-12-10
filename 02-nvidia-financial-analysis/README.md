# NVIDIA Financial Statement Analysis & ETF Return Conversion

**Question:** How have NVIDIA's sales, profitability and R&D intensity changed since 1996? And what is the average daily return behind each monthly return of the VTI ETF?

**[View the notebook (code, results and charts) →](nvidia-financials-and-etf-returns.ipynb)**

## What I did
- **Data cleaning:** Reduced a 981-column Compustat extract to the 8 fields needed, converted dates, and confirmed the data frequency from the gaps between reporting dates.
- **Analysis:** Calculated annual sales growth, gross profit and R&D spending as a share of operating profit (EBITDA) for 28 fiscal years. Retrieved values using positional, boolean and label-based indexing.
- **ETF returns:** Wrote a function that counts trading days in each month, then converted VTI's monthly returns into average daily returns.
- **Visualization:** Charted NVIDIA's annual sales growth and VTI's average daily return by month.

## Key findings
- NVIDIA's sales grew 126% in fiscal 2023, its fastest growth since fiscal 1999.
- R&D spending exceeded operating profit (EBITDA) in 14 of 28 years, reflecting a highly competitive, innovation-led industry. In fiscal 2023 it fell to 25% of EBITDA as profits surged.

![NVIDIA annual sales growth](images/sales-growth.png)

**Tools:** Python, pandas, Matplotlib · **Data:** Compustat · **Course:** Computational Finance
