# Social Security Access in India: An Econometric Analysis

## About the Project

This project examines access to social security among workers in India, with a focus on the role of employment type, wage levels, enterprise formalisation and socio-economic characteristics.

The study uses pooled cross-sectional data from six rounds of the Periodic Labour Force Survey (PLFS), covering the period 2018–19 to 2023–24.

## Research Question

How do employment type and wage levels affect access to social security among workers in India?

## Data

The analysis uses PLFS worker-level data covering 724,068 observations across six survey rounds.

The study examines social security access in relation to:

- Employment type
- Wage/income levels
- Enterprise registration
- Rural–urban location
- Gender
- Education
- Age
- COVID-19 period

The original microdata are not included in this repository.

## Methodology

The analysis includes:

- Data cleaning and preprocessing
- Exploratory Data Analysis
- Binary Logistic Regression
- Marginal Effects
- ROC-AUC analysis
- Confusion Matrix
- Interpretation of empirical results

## Key Findings

- Only 16.8% of workers in the sample had access to at least one form of social security.
- Higher earnings are strongly associated with greater access to social security.
- Workers in registered enterprises have substantially higher social security coverage than workers in unregistered enterprises.
- Social security coverage is considerably higher in urban areas than in rural areas.
- The analysis finds persistent differences in access across employment and socio-economic groups.

  ![Social Security Coverage](figures/social_security_coverage.png)

## Model Performance

The logistic regression model achieved:

- Accuracy: 88.0%
- ROC-AUC: 0.897

## Policy Relevance

The findings highlight the importance of expanding social protection beyond employer-linked arrangements and improving access for workers in informal and vulnerable employment.

The study points towards more inclusive and portable social protection systems that address differences in income, enterprise formalisation and labour-market conditions.

## Tools

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Econometric Analysis

## Project Files

- `code/` – Jupyter Notebook containing the analysis
- `figures/` – Project graphs and visualisations
- `report/` – Term paper
