# Statistical Analysis of Morocco’s Fossil CO₂ Emissions (1977–2022)

This repository contains a complete statistical analysis of Morocco’s fossil CO₂ emissions
from 1977 to 2022. The analysis was performed using Python in a Jupyter Notebook and
includes descriptive statistics, assumption testing, hypothesis testing, regression
modelling, and correlation analysis.

## Contents

- `Comprehensive_Statistical Study of Morocco’s CO₂ Emissions (1977–2022).ipynb`  
  The full Jupyter Notebook containing all code, figures, tables, and explanations.

- `figures/`  
  Contains all PNG figures generated during the analysis, including:
  - Trend plots
  - Period comparisons
  - Correlation heatmap
  - Regression diagnostics
  - Distribution plots
  - Pairplot and boxplots

- `tables/`  
  Contains all CSV tables generated during the analysis, including:
  - Welch ANOVA results
  - Games–Howell post-hoc comparisons
  - Regression coefficient tables (OLS and WLS)

## Methods Used

The notebook applies the following statistical techniques:

- Descriptive statistics and visualisation  
- Shapiro–Wilk normality tests  
- Levene’s test for variance homogeneity  
- Welch ANOVA for unequal variances  
- Games–Howell post-hoc comparisons  
- Welch two-sample t-test (Pre-2000 vs Post-2000)  
- Ordinary Least Squares (OLS) regression  
- Weighted Least Squares (WLS) regression  
- Pearson correlation analysis  
- Diagnostic and exploratory plots

## Key Findings

- Morocco’s fossil CO₂ emissions increased substantially from 1977 to 2022.
- Significant differences exist between the Early, Mid, and Recent periods.
- Post-2000 emissions are significantly higher than pre-2000 emissions.
- CO₂ emissions per capita are the strongest predictor of total fossil CO₂ emissions.
- WLS regression provides more reliable estimates due to heteroskedasticity.
- Strong positive correlations exist among population, per-capita emissions, and total emissions.

## Requirements

To run the notebook, install the following Python libraries:

- pandas  
- numpy  
- seaborn  
- matplotlib  
- scipy  
- statsmodels  
- pingouin  

## How to Run

1. Open the Jupyter Notebook (`Comprehensive_Statistical Study of Morocco’s CO₂ Emissions (1977–2022).ipynb`).
2. Run all cells in order.
3. All figures and tables will be saved automatically into the `figures/` and `tables/` folders.

## Author

This analysis was completed as part of an academic project on statistical modelling, Climate change, and
environmental data analysis.

