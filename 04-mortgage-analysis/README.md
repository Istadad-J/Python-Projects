# Mortgage Amortization & Discount Points Analysis

**Question:** What does a 30-year mortgage really cost, and when is it worth paying a discount point to lower the rate?

**[View the notebook (code, results and charts) →](mortgage-amortization-and-points.ipynb)**

*Team project (4 members).*

## What I did
- **Modeling:** Built a month-by-month amortization schedule for a $400,000 home with 20% down at 7.1% over 30 years, including a final-payment adjustment that clears the balance exactly.
- **Analysis:** Wrote a reusable present-value function comparing a no-points loan with a one-point loan (rate cut to 6.85%) for every holding period from 1 to 30 years, discounting at 4%.
- **Visualization:** Charted the outstanding balance, principal vs. interest over time, and the present value of each option.

## Key findings
- The fixed monthly payment is $2,150.50. Total interest of $454,181 exceeds the $320,000 borrowed.
- Monthly principal payments overtake interest payments at around year 21.
- Paying one point lowers the present cost of the loan for any holding period beyond roughly 4–5 years. The saving grows from $376 at 5 years to $8,042 at 30 years.

![Present value: points vs no points](images/points-vs-no-points-pv.png)

![Principal vs interest payments over time](images/principal-vs-interest.png)

**Tools:** Python, NumPy, Matplotlib · **Course:** Computational Finance
