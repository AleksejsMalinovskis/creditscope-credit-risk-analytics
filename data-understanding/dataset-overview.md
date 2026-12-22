# Dataset Overview

## 1. Data Source

The primary dataset used in the CreditScope project is the LendingClub historical accepted loans dataset.

**Dataset file:** `accepted_2007_to_2018Q4.csv.gz`

**Source:** [LendingClub Dataset — Kaggle](https://www.kaggle.com/datasets/wordsforthewise/lending-club)

The dataset contains historical information about consumer loans issued by LendingClub between 2007 and 2018.

## 2. Dataset Size

Initial inspection using Python confirmed the following:

| Metric | Value |
|---|---:|
| Total loan records | 2,260,701 |
| Total columns | 151 |
| Compressed file size | 374.4 MB |
| File format | CSV (GZIP compressed) |

## 3. Main Data Categories

The dataset contains several categories of information:

- **Loan Information:** Loan amount, interest rate, installment, loan term and loan grade.
- **Borrower Profile:** Annual income, employment length and home ownership.
- **Credit History:** FICO scores, debt-to-income ratio, delinquencies and credit utilization.
- **Loan Performance:** Loan status, payments, recoveries and outstanding principal.
- **Financial Difficulties:** Hardship information and debt settlement records.

## 4. Loan Status Distribution

The initial analysis identified the following loan statuses:

| Loan Status | Number of Loans |
|---|---:|
| Fully Paid | 1,076,751 |
| Current | 878,317 |
| Charged Off | 268,559 |
| Late (31-120 days) | 21,467 |
| In Grace Period | 8,436 |
| Late (16-30 days) | 4,349 |
| Does not meet the credit policy: Fully Paid | 1,988 |
| Does not meet the credit policy: Charged Off | 761 |
| Default | 40 |
| Missing Status | 33 |

## 5. Initial Default Definition

For the initial credit risk analysis, the target variable will be defined as follows:

- `1` — Charged Off or Default.
- `0` — Fully Paid.

Loans with unresolved statuses, including Current, Late and In Grace Period, will initially be excluded from binary default model training.

Loans marked as not meeting LendingClub's credit policy will also be excluded from the initial modelling population.

## 6. Initial Data Quality Considerations

Several issues will require further investigation:

- Missing values across selected features.
- Duplicate loan records.
- Inconsistent or unexpected data types.
- Potential outliers in financial variables.
- Target leakage from post-origination variables.
- Loan statuses that do not represent final outcomes.

## 7. Important Limitations

The dataset represents historical US consumer lending activity from LendingClub.

The findings and predictive models should not be assumed to generalize directly to other markets, including Finland.

The dataset will be used for educational and portfolio purposes. The predictive model will support analytical decision-making rather than automatically approve or reject loan applications.

## Initial Data Quality Assessment

The initial data quality assessment covered all 2,260,701 records in the LendingClub accepted loans dataset.

### Missing Values

The selected key columns contain very few missing values:

- Most selected columns have only 33–37 missing values.
- The `dti` column contains 1,744 missing values (0.08%).
- No selected column has a significant missing-value problem.

### Duplicate Records

The `id` column was checked for duplicate loan identifiers.

- Total records: 2,260,701
- Unique loan IDs: 2,260,701
- Duplicate loan IDs: 0

Each loan record has a unique identifier.

### Initial Conclusion

The dataset has a low proportion of missing values in the selected columns and no duplicate loan identifiers. Further data quality checks are required to identify invalid values, outliers, and potential inconsistencies.

## DTI Data Quality Investigation

An investigation of unusual DTI values identified 137 special observations:

- DTI = 999: 135 records.
- DTI = -1: 2 records.

The value 999 appears to be a special or invalid value rather than a realistic DTI percentage. The two negative DTI observations are also considered invalid for the purpose of this analysis.

Additionally, 2,561 records have DTI values above 100. Most of these observations have values other than 999 and should not automatically be treated as invalid.

### Initial Data Treatment Decision

For the analytical dataset:

- DTI values equal to 999 will be treated as missing.
- Negative DTI values will be treated as missing.
- Other DTI values above 100 will be retained for further investigation.
- The original raw dataset will remain unchanged.

These decisions will be reviewed during the data cleaning stage.

## Annual Income Data Quality Investigation

An investigation of annual income identified several unusual observations:

- 1,667 records have an annual income of $0.
- 583 records have an annual income above $1,000,000.
- The median annual income is $65,000.
- The 99th percentile is $270,000.
- The maximum recorded annual income is $110,000,000.

The highest income observations also include relatively small loan amounts, which raises questions about the reliability of some reported values.

### Initial Data Treatment Decision

- Annual income values equal to $0 will be flagged for further investigation.
- Annual income values above $1,000,000 will be flagged as potentially unusual.
- No observations will be removed or modified at this stage.
- Final treatment decisions will be made during the data cleaning phase.
