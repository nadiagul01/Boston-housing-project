# Boston Housing Regression Analysis & Critical Review

Overview
This project presents a comprehensive regression analysis of the Boston Housing Dataset, replicating and critically evaluating the methodology proposed by Zhang (2021), which combines Spearman Correlation-based Feature Selection with Ordinary Least Squares (OLS) Regression for house price prediction.
The study extends the original work by performing extensive Exploratory Data Analysis (EDA), validating OLS assumptions, implementing Ridge and Lasso Regression with Cross-Validation, and providing a critical assessment of the original methodology.

---

Objectives

* Replicate Zhang (2021)'s Spearman + OLS regression pipeline.
* Perform comprehensive Exploratory Data Analysis (EDA).
* Apply data preprocessing and feature engineering techniques.
* Evaluate OLS assumptions:

  * Linearity
  * Normality
  * Homoscedasticity
  * Multicollinearity
* Compare OLS, Ridge, and Lasso Regression models.
* Critically analyze the strengths and limitations of the original study.
---

Dataset
The Boston Housing Dataset contains 506 observations with socioeconomic, environmental, and geographic attributes used to predict median house prices (MEDV).
Target Variable
* MEDV – Median value of owner-occupied homes

Selected Features
* CRIM
* ZN
* INDUS
* NOX
* RM
* AGE
* DIS
* RAD
* TAX
* PTRATIO
* LSTAT

---

Project Workflow
1. Exploratory Data Analysis (EDA)
* Dataset overview
* Missing value analysis
* Duplicate record detection
* Distribution and skewness analysis
* Pearson and Spearman correlation analysis
* Outlier detection using:

  * IQR Method
  * Z-Score Method

2. Data Preprocessing
* Missing value verification
* Outlier treatment using Winsorization
* Feature scaling using StandardScaler
* Train-test split (80:20)

3. Feature Selection
* Spearman Rank Correlation
* Threshold: |ρ| ≥ 0.3

4. Model Development
 Ordinary Least Squares (OLS)
* Baseline model replication

Ridge Regression
* L2 Regularization
* Hyperparameter tuning using 10-Fold Cross Validation

Lasso Regression
* L1 Regularization
* Hyperparameter tuning using 10-Fold Cross Validation
---

OLS Assumption Testing
Linearity
Residual vs. Fitted plots with LOWESS smoothing.

Normality
* Shapiro-Wilk Test
* Q-Q Plot
* Residual Histogram

Homoscedasticity
* Breusch-Pagan Test

Multicollinearity

* Variance Inflation Factor (VIF)
* Condition Number Analysis

---

Results

| Model | Test R² | Adjusted R² | RMSE   | MAE    |
| ----- | ------- | ----------- | ------ | ------ |
| OLS   | 0.7652  | 0.7365      | 3.3895 | 2.3182 |
| Ridge | 0.7648  | 0.7360      | 3.3924 | 2.3175 |
| Lasso | 0.7647  | 0.7360      | 3.3928 | 2.3190 |

Key Findings

* OLS achieved the highest predictive performance.
* Ridge and Lasso produced nearly identical results.
* Regularization was not necessary for prediction accuracy but improved coefficient stability.
* Significant violations of normality and homoscedasticity were detected.
* Moderate multicollinearity existed between RAD and TAX features.

---

Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* SciPy
* Scikit-Learn
* StatsModels

Running the Project

1. Clone the repository:

```bash
git clone https://github.com/nadiagul01/boston-housing-regression-analysis.git
```

2. Navigate to the project directory:

```bash
cd boston-housing-regression-analysis
```

3. Install dependencies:
pip install -r requirements.txt

Future Improvements

* Apply HC3 Robust Standard Errors.
* Implement Elastic Net Regression.
* Explore non-linear regression models.
* Perform feature interaction analysis.
* Compare advanced ensemble models such as Random Forest and Gradient Boosting.

Reference

Zhang, Y. (2021). Boston Housing Price Prediction Using OLS Regression with Spearman Feature Selection.
