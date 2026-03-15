# Econometrics Module

The `econometrics/` module provides implementations of five causal inference methods in Python and two in R, with sample data for testing.

---

## Contents

| File | Language | Method |
|------|----------|--------|
| `difference_in_differences.py` | Python | DiD with parallel trends, covariates, visualization |
| `propensity_score_matching.py` | Python | PSM with balance assessment, ATT estimation |
| `regression_discontinuity.py` | Python | Sharp RDD with bandwidth selection, density test |
| `instrumental_variables.py` | Python | 2SLS with first-stage F-test diagnostics |
| `sensitivity_analysis.py` | Python | Rosenbaum bounds, placebo tests, permutation inference |
| `did_analysis.R` | R | DiD with event study plots using ggplot2 |
| `psm_analysis.R` | R | PSM using MatchIt with balance diagnostics |
| `sample_program_data.csv` | Data | 20-row simulated program evaluation dataset |

---

## Python Methods

### Difference-in-Differences

```python
from econometrics.difference_in_differences import did_estimate, parallel_trends_test

result = did_estimate(df, outcome="score", treatment="treated",
                      time="period", post_period=2021, covariates=["age", "education"])
```

Key features: covariate controls, parallel trends test, event study coefficients, optional visualization.

### Propensity Score Matching

```python
from econometrics.propensity_score_matching import psm_analysis

result = psm_analysis(df, outcome="score", treatment="treated",
                      covariates=["age", "income", "education"], caliper=0.1)
```

Key features: logistic propensity model, nearest-neighbor matching, standardised mean differences, ATT with standard errors.

### Regression Discontinuity

```python
from econometrics.regression_discontinuity import rdd_estimate

result = rdd_estimate(df, outcome="score", running_var="poverty_index",
                      cutoff=50, bandwidth=10)
```

Key features: local linear regression, Imbens-Kalyanaraman bandwidth, McCrary density test, optional RDD plot.

### Instrumental Variables

```python
from econometrics.instrumental_variables import iv_2sls

result = iv_2sls(df, outcome="score", endogenous="program_intensity",
                 instrument="distance_to_center", covariates=["age"])
```

Key features: 2SLS estimation, first-stage F-statistic, weak instrument detection.

### Sensitivity Analysis

```python
from econometrics.sensitivity_analysis import rosenbaum_bounds, placebo_test

bounds = rosenbaum_bounds(treatment_effects, gamma_range=[1.0, 1.5, 2.0])
placebo = placebo_test(df, outcome="score", treatment="treated", placebo_var="region")
```

Key features: Rosenbaum bounds for hidden bias, placebo outcome tests, permutation inference.

---

## R Methods

### DiD in R

```r
source("econometrics/did_analysis.R")
# Produces event study coefficient plot with ggplot2
```

### PSM in R

```r
source("econometrics/psm_analysis.R")
# Uses MatchIt for matching, produces balance diagnostics
```

---

## Sample Data

`sample_program_data.csv` contains 20 observations with fields: id, treatment, pre_score, post_score, age, income, education, district, poverty_index, distance_to_center. Designed to work across all five methods.
