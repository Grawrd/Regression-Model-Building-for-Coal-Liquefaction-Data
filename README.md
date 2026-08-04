# Belle Ayr Liquefaction Regression Analysis

## Overview

This project develops a multiple linear regression model for the Belle Ayr coal-liquefaction dataset. The objective was to predict carbon dioxide output using seven process variables measured across 27 experimental runs.

The analysis follows a complete regression model-building workflow, including variable selection, model validation, assumption checking, influence diagnostics, and bootstrap inference.

## Methods

- Full multiple linear regression
- All-possible-subsets regression
- Mallows' Cp, adjusted R², MSRes, and PRESS
- Bidirectional stepwise regression
- Leave-one-out validation using PRESS
- Residual and influence diagnostics
- Shapiro-Wilk, Breusch-Pagan, and Durbin-Watson tests
- Variance inflation factors
- Nonparametric bootstrap with 1,000 resamples

## Key Results

Both subset selection and stepwise regression selected solvent total and hydrogen consumption as predictors.

The selected model achieved:

- R²: 0.6996
- Adjusted R²: 0.6746
- Predicted R²: 0.5694
- PRESS: 3,388.60

Residual analysis supported normality and independence, but indicated nonconstant variance. The analysis therefore recommends applying a variance-stabilizing transformation and repeating the model-building process.

## Technologies

- R
- R Markdown
- `readxl`
- `leaps`
- `car`
- `lmtest`

## Repository Contents

- `Project_Gerard_Jaena.Rmd` — analysis and model-building code
- `Regression Model Building for Belle Ayr Liquefaction Data.pdf` — final report

## Author

Gerard Jaena
