# Statistics for Data Analysis

## Course Summary

This course was completed as part of the Master’s Degree in Artificial Intelligence program. The linked projects apply statistical reasoning to salary prediction and online experiment evaluation. They include exploratory analysis, ordinary least squares regression, coefficient interpretation, A/B test analysis, conversion-rate comparison, and evidence-based recommendations from statistical results.

## Completed Projects

| Project | Repository | Description |
|---|---|---|
| Project 1 | [Repository](https://github.com/gour6380/Salary-Prediction-Linear-Regression) | Models salary using exploratory analysis and OLS regression. |
| Project 2 | [Repository](https://github.com/gour6380/Udacity-AB-Test-Results-Analysis) | Evaluates whether a treatment page improves conversion rate. |

### Project Details

#### Project 1: Salary Prediction with Linear Regression

**High-level goal:** Predict salary from a structured 375-row dataset while explaining how experience, job-title keywords, education level, and gender indicators relate to modeled compensation.

**Technologies used:** Python 3.13, Jupyter Notebook, pandas, NumPy, Matplotlib, SciPy, statsmodels, OLS regression, feature engineering, residual diagnostics

**Scope:** The notebook loads `salary_data.csv`, drops incomplete rows, engineers binary title and education predictors, fits full and reduced OLS models, and reports residual plots, Q-Q diagnostics, RMSE, MAE, R-squared, confidence intervals, and coefficient interpretations. The README records a reduced-model R-squared near 0.914 and highlights effects for experience, senior-title, and PhD indicators.

#### Project 2: Udacity A/B Test Results Analysis

**High-level goal:** Analyze an e-commerce A/B test to determine whether a treatment page improves conversion rate compared with the control page, including country-level conversion comparisons.

**Technologies used:** Python, Jupyter Notebook, pandas, NumPy, Matplotlib, `ab_data.csv`, simulation under the null, conversion-rate hypothesis testing

**Scope:** The repository centers on `analyze_ab_test_results_project.ipynb`, using exploratory conversion analysis, group and country comparisons, null-hypothesis simulation, statistical interpretation, and a final decision recommendation. The README also references the accompanying PDF analysis artifact used to document the work.

## Certificate

![Certificate](../../certificates/images/statistics-for-data-analysis.png)
