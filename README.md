# DS-A3 · Regression Baseline and Diagnostics

Continues the course case (Roszkowska et al. 2021, *Entropy* 23:563, CC BY 4.0), using the frozen DS-A1 data.

**Task:** predict each city's share of residents satisfied with air quality (μ of C8) from the other nine services, hesitation, region and capital status, for cities in **unseen countries**.

**Result:** the pre-specified 3-feature OLS model (noise, cleanliness, green spaces) is the best of 8 candidates.
- **Cross-validation:** RMSE 0.110 vs 0.207 for the mean.
- **Test set:** RMSE 0.140 vs 0.206, gain 0.066 (country-cluster 95% CI 0.020–0.123).
- **More features:** the 15-feature models (OLS, ridge, lasso, L2 fractional logit) are all worse.
- **Diagnostics:** heteroscedasticity (Breusch–Pagan p = 0.021) → HC3 standard errors.
- **Coefficients:** association only, not causal.

## Files
```
data/city_metadata.csv          country, region, capital (compiled; verify)
data/a3_split.csv + SPLIT.sha256 frozen country-grouped split (64 train / 19 test)
src/a3models.py                 split, fractional logit, OLS diagnostics (BP, Cook's D, HC3, VIF)
notebooks/DS-A3_regression_baseline.ipynb   executed notebook (seed 20261021)
results/                        a3_results.json, model_comparison.csv, slices.csv, error_cases.csv, predictions, learning curves, coefficient stability
figures/                        diagnostics, learning curves, slices & errors, complexity
report/                         DS-A3_report.docx, DS-A3_report.pdf, DS-A3_calculations.xlsx (2,598 live formulas)
SPLIT_AND_LEAKAGE_AUDIT.md  CLAIM_BOUNDARY_AND_REPRODUCTION.md  requirements-lock.txt  AI_USE_LOG.md  SUMMARY.md
```
Reproduce: see `CLAIM_BOUNDARY_AND_REPRODUCTION.md`. Tag: `ds-a3-v1.0`.
