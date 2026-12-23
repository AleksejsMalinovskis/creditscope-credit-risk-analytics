# Data Cleaning Plan

## 1. Objective

The objective of this stage is to prepare a reliable analytical dataset for SQL analysis, exploratory data analysis, business intelligence reporting, and predictive modeling.

The original raw dataset will remain unchanged. All cleaning operations will be performed on a separate analytical dataset.

## 2. Initial Data Cleaning Decisions

| Data Field | Identified Issue | Planned Treatment |
|---|---|---|
| DTI | Values equal to 999 | Treat as missing |
| DTI | Negative values | Treat as missing |
| DTI | Values above 100, excluding 999 | Retain for further investigation |
| Annual Income | Values equal to 0 | Flag for investigation |
| Annual Income | Values above $1,000,000 | Flag for investigation |
| Loan Status | Unresolved statuses | Exclude from the initial default analysis and modeling dataset |
| Loan Status | Missing values | Exclude from the initial modeling dataset |
| FICO Range | Two highly correlated boundary columns | Create one FICO midpoint feature for analysis and modeling |

## 3. Target Variable Definition

A binary target variable will be created:

- `default_flag = 1`: Charged Off or Default.
- `default_flag = 0`: Fully Paid.

Loans with unresolved statuses, missing statuses, or historical credit-policy statuses will be excluded from the initial modeling dataset.

## 4. Data Leakage Prevention

Only information available at or before loan origination should be considered for the initial probability of default model.

Post-origination information, including payment history and final loan performance fields, must not be used as predictive features.

## 5. Data Integrity

- Preserve the original raw dataset.
- Document all cleaning and transformation decisions.
- Avoid deleting unusual observations without investigation.
- Validate row counts and missing values after cleaning.
- Keep the cleaning process reproducible.

## 6. Next Steps

1. Review the selected variables and their data types.
2. Define the analytical dataset structure.
3. Apply the agreed cleaning rules.
4. Validate the cleaned dataset.
5. Prepare the data for SQL Server and subsequent analysis.
