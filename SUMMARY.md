Continuing the course case study (Roszkowska et al. 2021, Entropy 23:563; intuitionistic fuzzy satisfaction data for 83 European cities, 2019), I built a regression baseline. It predicts each city's share of residents satisfied with air quality (μ of criterion C8) from satisfaction with the other nine services, the share of "don't know" answers, region and capital status.

To avoid leakage, I excluded every variable that contains the target, including the IF-TOPSIS score. I froze a country-grouped, region-stratified split (64 training and 19 test cities, no shared countries) with a SHA-256 hash. All tuning used nested grouped cross-validation on the training set. I chose the model by cross-validation and the one-standard-error rule before scoring the test set once.

Eight candidates were compared: two naive baselines, OLS with three or fifteen features, ridge, lasso, and fractional logistic regression with and without L2. The three-feature OLS (noise, cleanliness, green spaces) won with CV RMSE 0.110, against 0.207 for the mean. On the test set it reached RMSE 0.140 against 0.206, a gain of 0.066 (country-cluster bootstrap 95% CI 0.020–0.123). More features made predictions worse (0.133–0.151), and the learning curves show the full models still overfit.

Diagnostics found heteroscedasticity (Breusch–Pagan p = 0.021), so I report HC3 errors. Residuals look normal. Istanbul and Palermo are influential, and the largest errors (Ostrava, Graz, Kraków, Burgas) mark candidates for checking against objective pollution data. A deliberate leakage run shows that adding unsatisfied-with-air shares drives error to 0.013.

The coefficients are not causal: traffic is a common cause, the items share respondents, collinearity flips signs, and the analysis is at city level.
