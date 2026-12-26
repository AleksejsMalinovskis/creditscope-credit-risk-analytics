# Selected Dataset Columns

## 1. Objective

This document defines the initial set of columns selected from the original LendingClub dataset for the CreditScope analytical dataset.

The selected columns support:
- Exploratory Data Analysis (EDA)
- SQL-based portfolio analysis
- Business Intelligence reporting
- Credit risk segmentation
- Predictive modeling

## 2. Selected Columns

### Loan Information

- id
- loan_amnt
- funded_amnt
- term
- int_rate
- installment
- grade
- sub_grade
- purpose
- application_type
- issue_d

### Borrower Information

- annual_inc
- emp_length
- home_ownership
- verification_status
- dti
- fico_range_low
- fico_range_high
- addr_state
- zip_code

### Credit History

- delinq_2yrs
- inq_last_6mths
- open_acc
- total_acc
- pub_rec
- revol_bal
- revol_util
- pub_rec_bankruptcies
- earliest_cr_line

### Target Variable

- loan_status

A binary target variable named `default_flag` will be created during data preparation.

## 3. Excluded Fields

Post-origination fields that contain information about future loan performance will be excluded from the initial modeling dataset to prevent data leakage.

Examples include:
- total_pymnt
- total_rec_prncp
- total_rec_int
- recoveries
- last_pymnt_d
- last_pymnt_amnt
- last_fico_range_low
- last_fico_range_high

## 4. Future Adjustments

The selected column list represents the initial scope of the analytical dataset.

Additional columns may be included if further analysis identifies a clear business or analytical need.

All additions and exclusions will be documented.

## 5. Data Integrity

The original raw dataset will remain unchanged.

All transformations will be performed on a separate analytical dataset. 
