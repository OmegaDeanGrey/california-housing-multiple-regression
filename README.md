# California Housing — Multiple Linear Regression & Feature Engineering

## Project Overview

This project explores multiple linear regression and advanced feature-engineering techniques using the California Housing dataset. The objective is to investigate how predictor selection, polynomial terms, interaction effects, indicator variables, and logarithmic transformations influence model performance.

Five Ordinary Least Squares (OLS) regression models are developed, evaluated, and compared using Python and Statsmodels. Residual diagnostics are performed to assess statistical assumptions and identify limitations in the best-performing model.

## Learning Objectives

- Develop multiple linear regression models using Statsmodels.
- Incorporate polynomial terms to capture nonlinear relationships.
- Investigate interaction effects between independent variables.
- Construct binary indicator variables using statistical thresholds.
- Apply logarithmic transformations to continuous predictors.
- Compare regression models using R-squared, adjusted R-squared, AIC, and BIC.
- Evaluate statistical significance and confidence intervals.
- Assess regression assumptions through residual diagnostics.
- Distinguish statistical significance from practical significance.

## Technologies Used

- Python
- Pandas
- NumPy
- Statsmodels
- Scikit-learn
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook
- Visual Studio Code
- Git and GitHub

## Dataset

The project uses the California Housing dataset, available through Scikit-learn and derived from the 1990 United States Census.

The dataset contains 20,640 observations representing California census block groups.

### Primary Variables

| Variable | Description |
|---|---|
| MedInc | Median household income in units of $10,000 |
| AveRooms | Average number of rooms per household |
| HouseAge | Median house age in years |
| MedianHouseValue | Median house value in units of $100,000 |

The dataset is loaded from a local compressed archive to ensure reproducibility in environments without internet access.

## Methodology

### 1. Baseline Multiple Linear Regression

An initial OLS regression model is constructed using three independent variables:

- Median income
- Average rooms
- Median house age

This model establishes a baseline against which subsequent feature-engineering techniques are evaluated.

**R-squared: 0.512100**

### 2. Quadratic Regression

A polynomial feature, `MedInc_squared`, is created by squaring median income.

This allows the model to capture a nonlinear relationship between income and housing values while retaining the original predictors.

The negative quadratic coefficient indicates diminishing marginal effects of income on predicted housing values.

**R-squared: 0.520170**

### 3. Interaction Regression

An interaction feature, `MedInc_AveRooms`, is constructed by multiplying median income by average rooms.

This allows the estimated effect of average rooms to vary according to median income.

The interaction term produces only a marginal improvement in explanatory power and is not statistically significant at the 5% significance level.

- Interaction coefficient: 0.0021
- P-value: 0.174
- 95% confidence interval: [-0.001, 0.005]

**R-squared: 0.520213**

### 4. Indicator Variable Regression

A binary indicator variable, `HighIncome`, is constructed using the median income threshold.

Observations with median income strictly greater than the dataset median are assigned a value of 1. All remaining observations are assigned a value of 0.

The indicator variable is statistically significant under conventional OLS assumptions but provides only a modest improvement in explanatory power.

- Indicator coefficient: -0.0741
- P-value: < 0.001
- 95% confidence interval: [-0.113, -0.035]

**R-squared: 0.520496**

### 5. Logarithmic Regression

A natural logarithmic transformation is applied to average rooms, creating the feature `log_AveRooms`.

The transformed variable replaces the original average rooms predictor, while median income, its quadratic term, and house age are retained.

This transformation produces the strongest in-sample model performance among the five regression models.

**R-squared: 0.539497**

### 6. Residual Analysis

Residuals are extracted from the logarithmic regression model to verify that every observation has a corresponding prediction error.

**Residual shape:** `(20640,)`

Two diagnostic visualizations are generated:

- Residuals vs. fitted values plot
- Normal Q-Q plot

These visualizations assess residual variance, distributional assumptions, extreme prediction errors, and potential model limitations.

## Model Performance

| Model | R-squared | Explained Variance |
|---|---:|---:|
| Simple Linear Regression — Module 1 | 0.473400 | 47.3400% |
| Baseline Multiple Regression | 0.512100 | 51.2100% |
| Quadratic Regression | 0.520170 | 52.0170% |
| Interaction Regression | 0.520213 | 52.0213% |
| Indicator Regression | 0.520496 | 52.0496% |
| Logarithmic Regression | 0.539497 | 53.9497% |

### Information Criteria Comparison

| Model | AIC | BIC |
|---|---:|---:|
| Baseline Multiple Regression | 49,680 | 49,710 |
| Quadratic Regression | 49,340 | 49,380 |
| Interaction Regression | 49,340 | 49,390 |
| Indicator Regression | 49,330 | 49,370 |
| Logarithmic Regression | 48,490 | 48,530 |

Information criteria are approximate values taken from the rounded statistical summaries.

The logarithmic regression model achieves the highest R-squared and the lowest AIC and BIC, making it the preferred model among the evaluated candidates according to these in-sample metrics.

## Key Findings

- Multiple linear regression improves explanatory power relative to simple linear regression.
- Quadratic feature engineering captures nonlinear relationships between median income and housing values.
- Adding an interaction term does not necessarily produce a meaningful improvement in model performance.
- Statistical significance does not necessarily imply substantial practical significance.
- Logarithmic transformation produces the largest feature-engineering improvement observed in this experiment.
- The logarithmic model improves explained variance by approximately 6.61 percentage points compared with the original simple linear regression model.
- Improved model fit does not guarantee that regression assumptions are satisfied.

## Regression Diagnostics

### Residuals vs. Fitted Values

The residual plot reveals several important characteristics:

- Nonconstant residual variance, suggesting heteroscedasticity.
- A distinct downward-sloping boundary associated with the dataset's housing value ceiling.
- Extreme residuals indicating substantial prediction errors for some observations.
- Negative fitted housing values, illustrating a limitation of unconstrained linear regression.

### Normal Q-Q Plot

The Q-Q plot demonstrates departures from normality, particularly in the tails of the residual distribution.

| Diagnostic Statistic | Observed Value |
|---|---:|
| Skewness | 1.160 |
| Kurtosis | 5.813 |
| Jarque-Bera Statistic | 11,438.450 |
| Durbin-Watson Statistic | 0.901 |

The residual distribution exhibits positive skewness and heavier-than-normal tails. These findings indicate that conventional OLS inference should be interpreted cautiously.

## Limitations

- The California Housing dataset represents historical census data rather than contemporary housing market conditions.
- Recorded median housing values are capped at approximately $500,000.
- Residual diagnostics suggest violations of homoscedasticity and normality assumptions.
- The regression models use a limited subset of available housing predictors.
- Unconstrained linear regression can generate unrealistic negative housing value predictions.
- Reported performance metrics are calculated in-sample.
- Out-of-sample predictive performance has not been established through cross-validation or a held-out test dataset.
- Estimated regression coefficients represent statistical associations rather than established causal relationships.

## Potential Future Improvements

- Introduce additional demographic and geographic predictors.
- Evaluate multicollinearity using Variance Inflation Factors (VIF).
- Investigate heteroscedasticity-robust standard errors.
- Implement train-test splitting and cross-validation.
- Explore Ridge and Lasso regularization.
- Investigate models that account for the housing value ceiling.
- Compare regression performance against nonlinear machine learning algorithms.
- Explore spatial dependencies within the California Housing dataset.

## Project Structure

```text
california-housing-multiple-regression/
├── CGC6M4.ipynb
├── cal_housing.tgz
└── README.md
```

## Installation and Usage

### 1. Clone the repository

```bash
git clone https://github.com/OmegaDeanGrey/california-housing-multiple-regression.git
cd california-housing-multiple-regression
```

### 2. Install dependencies

```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn statsmodels joblib jupyter
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 4. Execute the notebook

Open `CGC6M4.ipynb` and execute all cells sequentially.

Ensure that `cal_housing.tgz` remains in the project directory to support local dataset initialization.

## Conclusion

This project demonstrates how multiple linear regression and feature engineering can improve the explanatory power of statistical models.

Among the evaluated techniques, logarithmic transformation provides the greatest improvement in model fit while maintaining a relatively parsimonious model structure. However, residual diagnostics reveal that important statistical limitations remain.

The results reinforce the importance of combining quantitative performance metrics with statistical inference, diagnostic visualization, and critical evaluation when developing regression models.

## Author

**Dean Grey**

Software Engineer | AI Engineering Fellow

- GitHub: [OmegaDeanGrey](https://github.com/OmegaDeanGrey)
- LinkedIn: [Dean Grey](https://www.linkedin.com/in/dean-grey-739377220/)

Developed as part of the Clarke University AI Engineering Fellowship.