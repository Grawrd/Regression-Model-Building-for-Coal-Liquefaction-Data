# Abstract

The goal of this project is to identify which process variables best predict 𝐶𝑂2 output from coal
liquefaction runs and to produce a model that could be used for future predictions.
This report develops a regression model for the Belle Ayr Liquefaction dataset (Table B.5,
Montgomery, Peck & Vining, 6th Ed.), consisting of 27 coal liquefaction runs with a 𝐶𝑂2
response and seven candidate process regressors. The all-possible regressions procedure and
stepwise regression both unanimously select the two-variable model 𝑦̂ = 2.5265 +
0.01852𝑥6 + 2.1858𝑥7 (solvent total and hydrogen consumption) (p. 6-8). Yielding results
$𝑅^2$- = 0.6996 (p.8), Adjusted 𝑅
2 = 0.6746 (p.8), and 𝑅𝑝𝑟𝑒𝑑𝑖𝑐𝑡𝑖𝑜𝑛
2 = 0.5694 (p.9). Residual
analysis shows normality is satisfied (Shapiro-Wilk p = 0.6981, p.11) and no nonlinearity is
detected in the residual versus regressor plots. But the constant variance assumption is violated
(Breusch-Pagan p = 0.03161 and fan shaped residuals vs. fitted plot, p.11 & 12). The
recommended remedial step is a variance stabilizing transformation on y, after which the full
model building process should be repeated. Observation 17 is identified as an outlier (R-student
= -3.05, p.10, row 17) and observation 19 as a high leverage point (ℎ19 = 0.4986 >
2𝑝
𝑛
=
0.2222, p.10). Bootstrap resampling (m=1000) confirms the stability of the coefficient estimates.


Introduction

Statistical Model building is an iterative process. Using the regression model building workflow
from Figure 1.8, combining data and subject matter theory to specify a candidate model, estimate
parameters, perform model adequacy checks, validate the model, and only then put it to use.
Whenever adequacy checking or validation fails, the process loops back to model specification.
This report applies that iterative strategy to the Belle Ayr Liquefaction data.

The Belle Ayr dataset describes a coal liquefaction process in which coal is converted into liquid
hydrocarbon products with the help of a solvent. 𝐶𝑂2 output serves as an index of process
performance and depends on operating conditions including space time, temperature, percent
solvation, oil yield, coal total, solvent total, and hydrogen consumption. The objective of this
project is to build a regression model predicting 𝐶𝑂2 from these process variables. Check
whether the resulting model satisfies the regression assumptions, and if it does not, describe the
next remedial steps that should be taken.
Assumptions. (1) The data follows 𝑦 = 𝑋𝛽 + 𝜀 with 𝜀 ~ 𝑁(0, 𝜎
2
𝐼). (2) All seven candidate
regressors are considered and the intercept is retained in every model. (3) All 27 observations are
used for model building, with PRESS providing leave one out validation because the sample is
too small for the 2p + 25 observation split for conventional data splitting. (4) Significance is
assessed at 𝛼 = 0.05.


Dataset

Table B.5 contains 27 Belle Ayr liquefaction runs. The response y is 𝐶𝑂2 output. The seven
candidate regressors are 𝑥1 = space time (min), 𝑥2 = temperature (°C), 𝑥3 = percent solvation, 𝑥4
= oil yield (g/100g MAF), 𝑥5 = coal total, 𝑥6 = solvent total, and 𝑥7 = hydrogen consumption.
All regressors are continuous. Temperature takes a handful of distinct values, but it is treated as
numeric rather than as a qualitative indicator. Two regressors warrant special attention: 𝑥5 and 𝑥6
are almost perfectly collinear as both scale with feedstock quantity. This near collinearity proves
important during the variable selection process.

Methods

Following the iterative regression model building workflow, the analysis proceeds through the
stages of model specification, parameter estimation, model adequacy checking, and model
validation.
(1) Fit the full model with all seven regressors
(2) Apply all possible regressions using Cp, Adjusted 𝑅
2
, MSRes, and PRESS as selection
criteria
(3) Apply stepwise regression as an independent check
(4) Estimate parameters for the selected model and evaluate coefficient significance, using
the F-test, ANOVA, and VIFs
(5) Perform model adequacy checking via the four standard diagnostic plots (residuals vs
fitted values, normal Q-Q, scale-location, residuals vs. leverage) and residuals vs.
regressor plots. Supplemented with Shapiro-Wilk test for normality and Breusch-Pagan
test for constant variance.
(6) Perform model diagnostics using R-student residuals, leverage h_ii, and PRESS residuals
(7) Validate the model via PRESS and 𝑅
2 Prediction
(8) Assess coefficient stability via bootstrap resampling with m = 1000.

Results

Full model and Variable Selection

The full seven regressor model is significant overall, F = 7.26 and p = 0.0002674 (p.2) with
SSRes = 2140.83 and 𝑅
2=0.728 (p.2) but only 𝑥6 reaches individual significance at 𝑎 = 0.05
with p = 0.0237 (p.2). The full model PRESS is extremely large at 7.47 × 109
, 𝑅
2 Prediction =
-949,618 (p.3). A direct consequence of the near perfect collinearity between 𝑥5 and 𝑥6, when
both are in the model some hat matrix diagonals approach 1.0. So, PRESS residuals 𝑒𝑖⁄1 − ℎ𝑖𝑖
explode. Confirming the full model is unreliable for prediction and motivates variable selection.
The adequacy checking stage has failed and the workflow loops back to model specification.
All possible regressions was run across all subset sizes with nbest = 10. The result is
unambiguous at 𝑦 ~ 𝑥6 + 𝑥7 is selected by every criterion simultaneously. Minimum Cp (-0.02),
adjusted 𝑅
2
(0.6746), minimum MSRes (98.4931), and minimum PRESS (3388.60) (p.4-7).
Adding further regressors produces only marginal gains in 𝑅
2 while worsening Cp and PRESS,
and every model containing both 𝑥5 and 𝑥6 yields an unstable PRESS value in the billions (p. 5-
6). Stepwise regression also arrives at the same model after adding 𝑥6 in step 1 and 𝑥7 in step 2,
with no further variables meeting the entry criterion (p. 7-8). Two independent selection
procedures converging to the same model provide strong justification for the choice of variables.

Selected Model and Parameter Estimation

The fitted model is 𝑦̂ = 2.5265 + 0.01852𝑥6 + 2.1858𝑥7 (p. 8). It is highly significant overall
(F = 27.95, 𝑝 = 5.391 × 10−7
, p. 8) with 𝑅
2 = 0.6996 and adjusted 𝑅
2 = 0.6746 (p. 8).
Solvent total (𝑥6) is the dominant predictor (t=6.742, p < 0.0001, p .8). Hydrogen consumption
(𝑥7) is also significant (t = 2.247, p = 0.0341, p. 8). The intercept is not significantly different
from zero (p = 0.4908, p.8) but is retained. Both VIFs equal 1.02 (p.9), so the selected model is
free of multicollinearity. SSRes = 2363.84 on 24 degrees of freedom (p.9).

Model Adequacy

Model adequacy was assessed through four standard diagnostic plots from plot(selected_model)
and residuals-versus-regressor plots (p.12-17), supplemented by formal hypothesis tests (p.11).
The residuals-versus-fitted-values plot (p.12) shows a fan shaped pattern. Residual spread is
small for small fitted values but grows substantially as 𝑦̂ increases. A classical signature of 
non-constant variance. The scale location plot (p.14) confirms the pattern visually with the
standardized residuals trending upward with fitted values. The Breusch-Pagan test quantifies the
violation, BP = 6.91, p = 0.03161 (p. 11), rejecting homoscedasticity at 𝛼 = 0.05 significance
level.
In contrast, the normal probability plot (p. 13) shows the residuals following the reference line
reasonably well and the Shapiro-Wilk test gives W = 0.9736, p = 0.6981 (p. 11), so normality is
satisfied. The residuals-versus-regressor plots for 𝑥6 (p. 16) and 𝑥7 (p. 17) show no systematic
curvature, so the linear functional form is adequate, and polynomial terms are not warranted. The
Durbin-Watson test gives DW=2.3318, p = 0.8127, fails to reject the null of no auto correlation.
So the independence assumption is satisfied. The adequacy checking stage produces a mixed
result. Normality and functional form are acceptable, but constant variance is not. The workflow
should loop back to model specification via a variance-correcting transformation.
Model Diagnostics: Outliers and Leverage
The diagnostic table reports R-student residuals, leverage values ℎ𝑖𝑖, and PRESS residuals for
each observation (p. 10). With p = 3, the leverage threshold 2𝑝⁄𝑛 = 0.2222 (p. 10). Observation
17 (y = 21.60 vs. 𝑦̂ = 44.80) is a clear outlier. Its R-student value of -3.05 (p. 10, row 17) exceeds
any reasonable magnitude threshold and its PRESS residual of -29.34 contributes roughly 860 to
the overall PRESS of 3388.60, about 25% of the total from a single observation. Observation 26
(y = 75.62, the largest response in the dataset) has R-student = 2.809 (p.10, row 26) and is also
flagged. Observation 19 has the highest leverage at ℎ19 = 0.4986 (p. 10, row 19), driven by an
extreme hydrogen consumption value (𝑥7 = 8.82 vs a mean near 2.0). It is a leverage point but
not a y-space outlier (R-student = -1.21). These observations were retained for the present
analysis but warrant investigation for possible errors.

Model Validation

PRESS provides leave one out validation, which is the appropriate approach here because n = 27
observations are below the minimum sample size of 2𝑝 + 25 = 31 (p = 3, parameters, intercept,
𝑥6, 𝑥7), that is recommended for data splitting. For the selected model, PRESS = 3388.60 and 𝑅
2
prediction = 1 − 𝑃𝑅𝐸𝑆𝑆⁄𝑆𝑆𝑇 = 0.5694 (p. 9). The degradation from 𝑅
2 = 0.6996 to 𝑅
2
prediction = 0.5694 is moderate and is largely attributable to observations 17 and 26.
A nonparametric bootstrap with 1000 resamples was used to assess coefficient accuracy (p. 17-
18). The bootstrap mean for 𝑥6 matches the OLS estimate exactly (0.0185) with a 95% percentile
interval of [0.0122, 0.0270]. The 𝑥7 interval [0.1892, 5.5435] is likewise strictly positive (p.18).
These results reinforce the parametric inference. The bootstrap standard error for 𝑥6 had already
stabilized by 𝑚 ≈ 200 (p. 18), confirming 1000 is more than sufficient.

Conclusions
Both the all possible regressions and stepwise regression selected the model 𝑦̂ = 2.5265 +
0.01852𝑥6 + 2.1858𝑥7 for predicting 𝐶𝑂2 output from the Belle Ayr Liquefaction data (p. 6-8).
The model is statistically significant overall and, in each coefficient, free of multicollinearity
(VIFs = 1.02, p. 9) and explains 70% of the variability in y. Normality of errors is satisfied and
no nonlinearity was detected. However, the constant variance assumption is violated, and
observation 17 is a clear outlier that inflates PRESS.
Because the residual spread increases with the fitted values, the next remedial step for the
violated assumption is a variance stabilizing transformation on y. First attempts include ln(y) or
√𝑦, a Box-Cox procedure would analytically identify the optimal power transformation 𝜆.
Weighted least squares is an alternative if the variance function can be estimated directly from
the data. Following the iterative workflow, after the response is transformed the full model
building process must be repeated on the transformed y to confirm whether the violation has
been resolved.
The 𝑅
2 prediction value of 0.5694 is moderate rather than strong. Observation 17 alone accounts
for roughly 25% of PRESS. If this is a recording error, removing it would substantially improve
predictive performance. If the predictive performance remains unsatisfactory even after the
transformation and outlier handling, the next step would be additional experimental runs.
The most immediate next step is therefore to apply a variance stabilizing transformation to y and
rerun the entire model building process on the transformed data


