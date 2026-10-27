# DS-A3 split and leakage audit

## Frozen split
* Unit: city (83). Grouping: **country** (36 countries). Stratification: region (West, North, South, East, Candidate).
* Rule: inside each region, countries are shuffled (seed 20261021) and whole countries are added to the test set without exceeding 25% of the region's cities.
* Result: **64 train cities (22 countries), 19 test cities (14 countries)**. Test per region: West 5, North 4, South 4, East 4, Candidate 2.
* No country appears in both sets (asserted in the notebook). Target means: train 0.610, test 0.613 (KS p = 0.94).
* Frozen file: `data/a3_split.csv`; SHA-256 `be3f07b412011c3a98f699dea1c3d4187a6c48cf8eb9acfb6f271e68fd38a4ea` in `data/SPLIT.sha256`. The notebook aborts if the split changes.
* Test cities: Athina, Budapest, Genève, Graz, Irakleio, Lefkosia, Luxembourg, Miskolc, Oslo, Ostrava, Podgorica, Praha, Reykjavík, Riga, Skopje, Tallinn, Wien, Zagreb, Zurich.

## Leakage checks
| Risk | Check | Outcome |
|---|---|---|
| Target leakage | ν_C8, π_C8 (complements of the target), IFT, IFT rank/class and classic TOPSIS (contain C8) excluded | Demonstration: adding ν_C8 gives CV RMSE 0.013 vs 0.138 — **failed run kept on record** |
| Group (country) leakage | grouped vs random 5-fold CV of OLS-full | random CV 0.115 vs grouped 0.138: random CV is optimistic by 17% |
| Preprocessing leakage | StandardScaler inside sklearn pipelines, re-fitted per fold | by construction |
| Tuning leakage | α chosen by inner grouped 4-fold CV inside each outer training fold (nested) | test set never used for tuning or selection |
| Selection leakage | model chosen by outer CV + 1-SE rule before scoring the test set; all test scores reported, choice not revisited | M1 OLS small chosen before test evaluation |
| Temporal | all data are 2019; publication 2020–21 | no future information in features |
| Metadata | country/region/capital compiled by the student from city names | to verify (AI_USE_LOG) |
