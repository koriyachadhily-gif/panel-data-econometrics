# Do Unions Really Raise Wages?

**Panel data econometrics: pooled OLS, fixed effects, random effects and the Mundlak approach**

Author: **Dr Koriya Chadhily**, PhD in Economics (econometrics)
Contact: koriyachadhily@gmail.com

---

## Question

Do union members earn more **because of** the union, or because they have unobserved characteristics (skills, motivation) that would have earned them higher pay anyway?

## Data

Vella and Verbeek (1998), *Journal of Applied Econometrics*. These are **real data**: 545 young American men followed from 1980 to 1987, i.e. 4,360 observations in a balanced panel.

## Approach

1. Variance decomposition into between (across individuals) and within (over time) variation.
2. Four estimators: pooled OLS, random effects, two-way fixed effects (individual and year), and the Mundlak approach.
3. Specification tests: F test, Breusch-Pagan, classic and robust (Mundlak) Hausman, Wooldridge serial correlation test.
4. Standard errors clustered by individual.

## Results

| | Pooled OLS | Random effects | **Fixed effects** |
|---|---|---|---|
| Union premium | +20.0% | +11.2% | **+8.3%** |
| Marriage premium | +11.4% | +6.6% | **+4.8%** |

- **The Hausman test rejects random effects** (χ² = 26.4, p = 0.003; the robust version gives p < 0.0001). Fixed effects are therefore retained.
- **More than half of the apparent union premium comes from positive selection**: people who join a union would have been better paid anyway.
- **The Mundlak approach** reproduces the fixed effects coefficients exactly. It also estimates the return to education, about +9.9% per year of schooling.
- **The errors are serially correlated** (Wooldridge test, p < 0.0001). Standard errors clustered by individual are therefore essential.

![Union premium by model](fig2_union_premium.png)

## Files

| File | Content |
|---|---|
| `union_wages_panel_data.ipynb` | Full notebook, with code, tests and interpretation |
| `union_wages_panel_data.html` | The same notebook, viewable in a browser without installing Python |
| `fig1_wages.png`, `fig2_union_premium.png` | Charts |

## Tools

Python: linearmodels, statsmodels, pandas, SciPy, matplotlib. The same analysis can be run in Stata (`xtreg`, `hausman`, `xtserial`) or R (`plm`).

*Reference: Vella, F. and Verbeek, M. (1998). Whose Wages Do Unions Raise? A Dynamic Model of Unionism and Wage Rate Determination for Young Men. Journal of Applied Econometrics, 13(2), 163–183.*
