# Regression Model Building for Belle Ayr Liquefaction Data (Table B.5)

One project that best demonstrates my technical strengths was a graduate regression analysis of the Belle Ayr coal-liquefaction dataset. Found in Introduction to Linear Regression Analysis, 5th edition, Montgomery, Peck and, Vining, Table B.5. I built an end-to-end modeling workflow in R to determine which of seven process variables best predicted CO₂ output across 27 experimental runs.

I began with a full multiple linear regression, then implemented exhaustive subset selection and bidirectional stepwise selection. I compared candidate models using Mallows’ Cp, adjusted R², residual mean square, and PRESS rather than relying on a single metric. Both methods selected solvent total and hydrogen consumption, producing a model that explained approximately 70% of the observed variation and achieved a leave-one-out predictive R² of 0.569.

I then assessed whether the model’s conclusions were statistically defensible. I evaluated multicollinearity, residual normality, constant variance, independence, functional form, outliers, and leverage using VIFs, diagnostic plots, Shapiro-Wilk, Breusch-Pagan, Durbin-Watson, R-student residuals, and PRESS residuals. This analysis revealed near-perfect collinearity in the full model, a high-leverage observation, potential outliers, and heteroscedasticity in the selected model. I recommended a variance-stabilizing transformation or weighted least squares, followed by rebuilding and revalidating the model.

Finally, I programmed a 1,000-sample nonparametric bootstrap to estimate coefficient uncertainty and confirm stability. This project demonstrates my strengths in R programming, statistical modeling, diagnostic reasoning, predictive validation, resampling, and clearly communicating results and limitations.

Included is my R code and Abstract.
