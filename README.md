# Wildfire Aerial Bucketing Analysis

A statistical analysis of factors associated with aerial bucketing use in Alberta wildfires, developed as a project for UBC STAT 301.

## Overview

This project uses an original dataset of **26,551 wildfire records** from Alberta (2006–2024), accessed through the `diversedata` R package. The objective is to investigate how environmental conditions and wildfire characteristics are associated with aerial bucketing use.

Observations with unknown bucketing status or missing modeling variables were excluded, so the modeling sample is smaller than the original dataset.

## Methods

- Data cleaning and exploratory analysis in R
- Multivariable logistic regression
- BIC-based backward variable selection
- 40% of the cleaned data for variable selection and 60% for final model fitting and inference
- Multicollinearity diagnostics and odds ratio interpretation

## Key Findings

In the fitted model, each **1°C increase in temperature** and each **1 metre/minute increase in fire spread rate** were associated with approximately **11% and 13% higher odds** of aerial bucketing, respectively, holding the other included variables constant.

Results represent statistical associations rather than causal effects.

## Files

- [Jupyter Notebook](Wildfire%20Aerial%20Bucketing.ipynb) — Complete R code, statistical analysis, and results.
- [HTML Report](Wildfire%20Aerial%20Bucketing.html) — Exported version of the notebook; download and open in a browser.

## Data Source

[Wildfire Dataset Documentation](https://diverse-data-hub.github.io/website_files/description_pages/wildfire.html) | [Alberta Open Government Data](https://open.canada.ca/data/en/dataset/a221e7a0-4f46-4be7-9c5a-e29de9a3447e)
