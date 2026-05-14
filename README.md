# secom-failure-analysis
Semiconductor manufacturing failure analysis using Random Forest
# Semiconductor Component Failure Analysis

## Problem
Identify process parameters causing failures in semiconductor manufacturing.

## Dataset
UCI SECOM Dataset — 1567 wafer samples, 590 process features

## Approach
- Missing value treatment (dropped >50% missing columns)
- Random Forest for feature importance
- Identified top 20 failure-contributing parameters

## Key Finding
Feature 64 is the strongest predictor of manufacturing failure.
Class imbalance (93.4% pass vs 6.6% fail) noted.

## Tools
Python, Pandas, Scikit-learn, Matplotlib, Seaborn

## Business Impact
Early failure detection can reduce semiconductor scrap cost significantly.
