# Multi-Channel Marketing Analysis: Multiple Linear Regression Evaluation

## 📌 Project Overview
This project focuses on building and evaluating a robust **Multiple Linear Regression (MLR)** model using Python and `statsmodels` to analyze the impact of multi-channel marketing spend on **Sales**. The dataset tracks marketing budgets across three distinct channels—**TV** (categorical tiers), **Radio** (continuous spend), and **Social Media** (continuous spend)—along with an evaluation of **Influencer** tiers. 

The goal of this analysis is to identify multicollinearity issues, fit a statistically sound Ordinary Least Squares (OLS) model, validate core regression assumptions via residual diagnostics, and deliver actionable, data-driven recommendations for budget allocation.

---

## 🎯 Project Goals
* **Detect & Address Multicollinearity:** Evaluate the relationships between independent variables using a Correlation Matrix and Variance Inflation Factors (VIF).
* **Fit a Robust Model:** Implement multivariate OLS regression while handling categorical predictors (`TV` and `Influencer`) through proper dummy encoding to avoid the dummy variable trap.
* **Validate OLS Assumptions:** Create diagnostic visualizations to check for Linearity, Normality, and Homoscedasticity of residuals.
* **Provide Strategic Business Insights:** Interpret adjusted regression statistics and coefficients to guide optimization of the marketing budget.

---

## 💻 Environment Setup

To run the analysis notebook, ensure you have Python installed along with the following required libraries:

```bash
pip install pandas numpy matplotlib seaborn statsmodels scipy
