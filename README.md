# Task 1: Data Cleaning and Preprocessing – Mall Customer Dataset

## Objective
To clean and preprocess the Mall Customer Segmentation dataset by handling missing values, duplicates, inconsistent formats, and ensuring the data is analysis-ready.

## Dataset
Source: Kaggle - Mall Customer Segmentation : https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python
File Name: Mall_Customers.csv  
Records: 200 rows  
Columns:
CustomerID
Gender
Age
Annual Income (k$)
Spending Score (1-100)

## Data Cleaning Steps
Loaded dataset and checked for missing and duplicate values.
Renamed columns to lowercase and removed spaces.
Standardized gender column values (`Male`, `Female`).
Verified and corrected data types for numerical columns.
Saved cleaned dataset as `Mall_Customers_CLEANED.csv`.

## Tools Used
Python (Pandas)

## Files in Repository
mall_cleaning.ipynb: Code for cleaning
Mall_Customers.csv: Original dataset
Mall_Customers_CLEANED.csv: Final cleaned dataset
README.md: Documentation
## ✅ Outcome
A clean and structured dataset ready for EDA or modeling.
