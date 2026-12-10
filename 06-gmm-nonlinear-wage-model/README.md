# GMM Estimation of a Nonlinear Wage Equation

**Question:** How much do education and work experience raise wages, once the shape of the experience effect is estimated rather than assumed?

**[View the notebook (code, results and charts) →](gmm-nonlinear-wage-model.ipynb)**

*Team project (2 members).*

## What I did
- **Nonlinear modeling:** Specified a Mincer wage equation with a power term in experience (5 parameters) and estimated it by the Generalized Method of Moments, using standardized instruments and OLS starting values.
- **Inference:** Calculated the analytical Jacobian and a heteroskedasticity-robust sandwich covariance matrix for standard errors, t-statistics and p-values.
- **Hypothesis testing:** Ran a t-test on the difference between coefficients and a joint Wald (χ²) test on two restrictions.

## Key findings
- Each additional year of schooling is associated with about 12% higher wages (t = 93.7).
- Returns to schooling and to experience are statistically different (t = 9.57).
- The joint restriction (return to schooling = 0.11 and exponent = 2) is strongly rejected (Wald χ² = 60.1 vs. a 5.99 critical value).

**Tools:** Python, NumPy, SciPy, pandas · **Course:** Nonlinear Econometrics
