# Ensemble-Response-Curve-Development

## Research Overview

This repository documents the development of a multimodel ensemble response curve
for Harmful Algal Blooms (HABs), by Smitom Borah.

The project combines predictions from five independent watershed and lake models —
UM/NCSU, Stanford, NOAA, LimnoTech, and Waterloo/UW — to build a single ensemble
response curve relating phosphorus (P) load reductions to a predicted cyanobacteria
index (CyI). Model-specific predictive uncertainty is estimated with a Hierarchical
Bayesian Model fit in Stan, combined with hydrologic uncertainty, and the individual
model response curves are weighted by inverse variance to produce the combined
ensemble curve. The analysis also estimates the percent P-load reduction needed to
reach a target CyI of 2.9, and produces a diagnostic plot of the ensemble response
curve with uncertainty ribbons.

## Technical Setup

The project requires R and RStudio.

- Install R from [CRAN](https://cran.r-project.org/)
- Install [RStudio Desktop](https://posit.co/download/rstudio-desktop/)
- Fork and clone this repository
- Open `Codes/ResponseCurveDevelopment.R` in RStudio

The script automatically installs any required packages that are missing
(`tidyverse`, `zoo`, `psych`, `readxl`, `loo`, `reshape2`, `gridExtra`, `truncnorm`,
`rstan`, `matrixStats`, `bayesplot`, `metR`, `knitr`, `kableExtra`) on first run.
It can be run in its entirety or line-by-line from RStudio. By default it loads the
pre-fit Bayesian model saved in `Data/model_fit_HBM0402_STAN.rds` rather than
re-fitting the Stan model, which is slow; the code to re-fit is present but
commented out.

## Data and Resources

All input data and the pre-fit Stan model live in the `Data/` folder:

- `AllModel_HABPredictions.xlsx` — observed and predicted CyI values across models
- `HydrologicUncertainty.xlsx` — hydrologic uncertainty estimates
- `UM_NCSU_RC.xlsx`, `Stanford_RC.xlsx`, `NOAA_RC.xlsx`, `LimnoTech_RC.xlsx`,
  `Waterloo_RC.xlsx` — individual model response curves
- `model_fit_HBM0402_STAN.rds` — saved fitted Stan model, for reproducibility
  without re-running the (slow) Bayesian fit

The full analysis code is in `Codes/ResponseCurveDevelopment.R`.
