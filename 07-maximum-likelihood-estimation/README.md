# Maximum Likelihood Estimation & Inference

**Question:** Can a hand-built maximum likelihood estimator recover a known parameter from simulated data, and do different standard-error methods agree?

**[View the notebook (code, results and charts) →](mle-bernoulli-inference.ipynb)**

*Team project (2 members).*

## What I did
- **Simulation:** Generated 10,000 Bernoulli draws with a known probability (p = 0.4).
- **Estimation:** Coded the log-likelihood and maximized it numerically with bounded L-BFGS-B, then checked the result against the closed-form solution.
- **Inference:** Calculated standard errors two ways, from the outer product of scores (OPG) and from the Hessian, and tested H₀: p = 0.5.

## Key findings
- The estimate (p̂ = 0.4015) matches the closed-form solution and sits close to the true value.
- Both standard-error methods give 0.0049, as theory predicts for a correctly specified model.
- H₀: p = 0.5 is decisively rejected (z = −20.1).

**Tools:** Python, NumPy, SciPy · **Course:** Nonlinear Econometrics
