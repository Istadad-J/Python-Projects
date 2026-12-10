# Mortgage REIT Leverage & Interest-Rate Scenarios

**Question:** How does leverage amplify a mortgage REIT's return on equity, and how sensitive is that return to interest-rate changes?

**[View the notebook (code, results and charts) →](mreit-leverage-roe-scenarios.ipynb)**

## What I did
- **Modeling:** Built a one-year model of a mortgage REIT funding a $100M mortgage-backed securities portfolio with $10M of equity and $90M of debt.
- **Scenario analysis:** Wrote a reusable function and looped it over yields from 3% to 7% to compare ROE across rate scenarios, flagging scenarios that wipe out equity.

## Key findings
- With 9:1 leverage, a 5% yield on the MBS becomes a 23% return on equity.
- Leverage cuts both ways: a 1-point fall in yields lifts ROE to 117%, while a 2-point rise to 7% wipes out the fund's equity.

**Tools:** Python · **Course:** Computational Finance
