# Business Requirements Document

## 1. Project Overview

**Project Name:** CreditScope — End-to-End Credit Risk & Business Analytics Platform

**Project Type:** End-to-End Data Analytics & Business Intelligence Project

**Industry:** Financial Services / Banking / FinTech

**Business Domain:** Consumer Lending & Credit Risk Management

### 1.1 Project Description

CreditScope is an end-to-end analytics project designed to analyse consumer loan portfolio performance, identify factors associated with loan defaults, evaluate borrower risk profiles, and support data-driven business decisions.

The project simulates an analytical solution for a financial institution that wants to improve its understanding of credit risk and monitor the performance of its loan portfolio.

Historical loan data will be processed and analysed using SQL and Python. Statistical analysis and machine learning techniques will be applied to identify risk patterns and estimate the probability of loan defaults. Power BI will be used to develop interactive dashboards that communicate key findings and business insights.

### 1.2 Project Objectives

The main objectives of CreditScope are to:

- Analyse historical consumer loan portfolio performance.
- Identify borrower and loan characteristics associated with credit defaults.
- Segment borrowers based on their credit risk profiles.
- Develop a predictive model to estimate the probability of loan default.
- Create interactive dashboards for monitoring business and credit risk indicators.
- Provide actionable recommendations based on analytical findings.

### 1.3 Technology Stack

| Technology | Purpose |
|---|---|
| Microsoft SQL Server 2022 | Database management and SQL analysis |
| Python | Data processing and statistical analysis |
| Pandas and NumPy | Data manipulation |
| Matplotlib and Seaborn | Data visualisation |
| Scikit-learn | Machine learning and predictive modelling |
| Power BI | Business intelligence and dashboards |
| Jupyter Notebook | Exploratory analysis and experimentation |
| Git and GitHub | Version control and project documentation |

### 1.4 Expected Deliverables

The project is expected to produce:

- Business Requirements Document (BRD).
- Data dictionary and data quality assessment.
- Relational database and Entity Relationship Diagram (ERD).
- SQL scripts for data preparation and analysis.
- Exploratory Data Analysis (EDA) report.
- Credit risk analysis and borrower segmentation.
- Machine learning model for credit default prediction.
- Interactive Power BI dashboards.
- Final business analysis report with recommendations.

## 2. Business Background

### 2.1 Industry Overview

Consumer lending is an important part of the financial services industry. Banks and other financial institutions provide loans to individuals for various purposes, such as debt consolidation, home improvement, education, and personal expenses.

Lending activities generate income through interest payments and fees. However, they also expose financial institutions to credit risk — the possibility that borrowers will fail to meet their repayment obligations.

Effective credit risk management is therefore essential for maintaining a healthy loan portfolio and supporting sustainable business performance.

### 2.2 Importance of Credit Risk Analysis

Financial institutions need to understand which factors influence the likelihood of loan defaults and how credit risk varies across different borrower segments.

Analysing historical loan data can help identify patterns related to:

- Borrower income and financial situation.
- Existing debt obligations.
- Loan amount and interest rate.
- Loan purpose and repayment term.
- Historical loan performance.
- Borrower credit risk classification.

These insights can support better risk monitoring, portfolio management, and lending policy decisions.

### 2.3 Role of Data Analytics

Modern financial institutions collect large amounts of data about borrowers and loan performance. However, raw data alone does not automatically provide useful business insights.

Data analytics helps transform historical information into meaningful indicators, trends, and risk assessments.

Through SQL, Python, statistical analysis, machine learning, and business intelligence tools, financial institutions can:

- Monitor loan portfolio performance.
- Identify borrower segments with elevated default rates.
- Understand relationships between borrower characteristics and loan outcomes.
- Estimate potential credit risk.
- Support management decisions with measurable evidence.

### 2.4 Business Context of CreditScope

CreditScope simulates an analytical initiative within a financial institution that aims to improve its understanding of consumer lending performance and credit risk.

The project uses historical loan data to explore portfolio characteristics, identify risk patterns, evaluate borrower segments, and develop analytical tools that support business decision-making.

The ultimate purpose is to demonstrate how data analytics can help a financial institution make more informed decisions while maintaining a balanced approach between business growth and credit risk management.

## 3. Business Problem Statement

### 3.1 Problem Description

The financial institution has access to historical consumer loan data but lacks a unified analytical approach to understanding overall portfolio performance and identifying credit risk patterns.

Although historical loan information contains valuable details about borrowers, loan characteristics, and repayment outcomes, this data needs to be systematically processed and analysed to generate meaningful business insights.

Without a structured analytical approach, it can be difficult to:

- Understand the overall performance of the loan portfolio.
- Identify borrower segments with higher default rates.
- Determine which borrower and loan characteristics are associated with loan defaults.
- Monitor changes in credit risk over time.
- Support business decisions with consistent and measurable indicators.

### 3.2 Business Impact

Insufficient visibility into credit risk and portfolio performance may lead to:

- Difficulty identifying potentially high-risk borrower segments.
- Limited understanding of the factors associated with loan defaults.
- Inefficient portfolio monitoring.
- Reduced ability to make data-driven lending and risk management decisions.
- Missed opportunities to improve business performance and risk management practices.

### 3.3 Proposed Analytical Solution

CreditScope aims to address these challenges by developing an integrated analytical solution based on historical consumer loan data.

The solution will combine database management, data analysis, statistical methods, predictive modelling, and business intelligence to provide a structured understanding of loan portfolio performance and credit risk.

The proposed solution will include:

- A structured database for storing and querying historical loan data.
- SQL-based analysis of loan portfolio performance and credit risk indicators.
- Python-based data exploration and statistical analysis.
- Borrower risk segmentation and credit default prediction.
- Interactive Power BI dashboards for monitoring key business and risk indicators.
- Business recommendations based on analytical findings.

The project will serve as a decision-support solution rather than an automated loan approval system.


## 4. Project Objectives

The primary objective of CreditScope is to develop an end-to-end analytical solution that demonstrates how historical consumer loan data can be used to evaluate business performance, identify credit risk patterns, and support data-driven decision-making.

The project is divided into the following objectives.

### 4.1 Loan Portfolio Performance Analysis

Analyse the historical loan portfolio to understand its size, composition, and performance over time.

Key activities:
- Measure the total number and value of issued loans.
- Analyse loan distribution by purpose, term, and borrower characteristics.
- Examine repayment outcomes and portfolio performance trends.
- Calculate relevant business performance indicators.

### 4.2 Credit Risk Identification

Identify borrower and loan characteristics associated with a higher likelihood of loan default.

Key activities:
- Calculate historical default rates.
- Analyse default rates across different loan grades and borrower segments.
- Investigate relationships between financial characteristics and loan outcomes.
- Identify segments with elevated credit risk.

### 4.3 Borrower Risk Segmentation

Group borrowers into meaningful segments based on their financial and loan characteristics.

Key activities:
- Analyse borrower income, debt-to-income ratio, and credit history indicators where available.
- Compare repayment outcomes across borrower groups.
- Identify segments with different levels of historical credit risk.

### 4.4 Predictive Credit Risk Modelling

Develop a machine learning model to estimate the probability of loan default using historical loan data.

Key activities:
- Prepare relevant features for predictive modelling.
- Develop a baseline classification model.
- Compare multiple machine learning algorithms.
- Evaluate model performance using appropriate classification metrics.
- Interpret model results and identify important predictive factors.

### 4.5 Business Intelligence and Reporting

Develop interactive Power BI dashboards to communicate the main analytical findings.

Key activities:
- Create an executive overview of loan portfolio performance.
- Develop a credit risk analysis dashboard.
- Visualise important business and risk indicators.
- Enable users to explore portfolio performance across different segments.

### 4.6 Business Recommendations

Translate analytical findings into practical business recommendations.

Key activities:
- Highlight borrower segments requiring closer risk monitoring.
- Identify important indicators for ongoing portfolio monitoring.
- Recommend potential improvements to risk analysis and business reporting.
- Explain the limitations of the analysis and predictive model.

## 5. Stakeholders

The CreditScope project considers several stakeholder groups within a financial institution. Each group has different responsibilities and analytical needs.

### 5.1 Senior Management

**Role:** Strategic decision-makers responsible for overall business performance.

**Information Needs:**
- Overall loan portfolio performance.
- Key business and credit risk indicators.
- Portfolio trends and potential risk areas.
- High-level insights supporting strategic decisions.

### 5.2 Risk Management Team

**Role:** Responsible for monitoring and managing credit risk exposure.

**Information Needs:**
- Historical loan default rates.
- Risk distribution across borrower segments.
- Factors associated with higher credit risk.
- Predictive model results and risk indicators.
- Changes in portfolio risk over time.

### 5.3 Credit Analysts

**Role:** Analyse borrower financial information and assess creditworthiness.

**Information Needs:**
- Borrower financial characteristics.
- Loan characteristics and repayment outcomes.
- Relationships between borrower profiles and default risk.
- Analytical insights supporting credit risk assessment.

### 5.4 Business Analysts

**Role:** Analyse business processes, performance indicators, and opportunities for improvement.

**Information Needs:**
- Business performance metrics.
- Loan portfolio composition and trends.
- Differences in performance across borrower segments.
- Data-driven recommendations for business improvement.

### 5.5 Data and BI Analysts

**Role:** Develop and maintain analytical datasets, reports, and dashboards.

**Information Needs:**
- Structured and reliable data.
- Data quality information.
- SQL queries and analytical datasets.
- KPI definitions and calculation logic.
- Interactive dashboards and reporting requirements.

### 5.6 Project Scope and Assumptions

CreditScope is a portfolio project developed to simulate an analytical solution for a financial institution.

The stakeholder groups described above represent the intended users of the proposed solution. They are hypothetical and are not actual participants in the project.

## 6. Business Requirements

The CreditScope analytical solution should address the following business requirements.

### 6.1 Loan Portfolio Overview

The solution must provide an overview of the historical consumer loan portfolio.

**Requirements:**
- Display the total number of issued loans.
- Calculate the total amount of issued loans.
- Analyse the distribution of loans by purpose, term, and borrower characteristics.
- Monitor changes in loan issuance over time.
- Provide an overview of loan repayment outcomes.

### 6.2 Credit Risk Analysis

The solution must enable users to analyse historical credit risk across different borrower and loan segments.

**Requirements:**
- Calculate the historical loan default rate.
- Compare default rates across loan grades.
- Analyse default rates by loan purpose and borrower characteristics.
- Identify segments with relatively high historical default rates.
- Examine relationships between financial indicators and loan repayment outcomes.

### 6.3 Borrower Segmentation

The solution must support the identification and comparison of borrower segments.

**Requirements:**
- Group borrowers using relevant financial and loan characteristics.
- Compare repayment outcomes across borrower segments.
- Identify differences in historical default rates between groups.
- Present segmentation results in an understandable format.

### 6.4 Predictive Credit Risk Analysis

The solution should include predictive analytics to estimate the probability of loan default.

**Requirements:**
- Use historical loans with known repayment outcomes for model development.
- Use relevant borrower and loan characteristics as model features.
- Compare multiple classification algorithms.
- Evaluate predictive performance using appropriate metrics.
- Explain the main factors influencing model predictions.

### 6.5 Business Intelligence and Reporting

The solution must present analytical findings through interactive dashboards and reports.

**Requirements:**
- Provide an executive overview of portfolio performance.
- Present detailed credit risk indicators.
- Allow users to explore data across relevant borrower and loan segments.
- Display key performance indicators using clear visualisations.
- Ensure that KPI definitions and calculations are documented.

### 6.6 Business Recommendations

The project should translate analytical findings into practical insights.

**Requirements:**
- Highlight segments with elevated historical credit risk.
- Identify important indicators for portfolio monitoring.
- Provide recommendations based on analytical evidence.
- Document data limitations and analytical assumptions.

## 7. Business Questions

The CreditScope project aims to answer the following business questions using historical consumer loan data.

### 7.1 Loan Portfolio Performance

1. How has the loan portfolio changed over time in terms of loan volume and total issued amount?
2. Which loan purposes account for the largest share of the portfolio?
3. How do loan amounts and interest rates vary across borrower segments?
4. What proportion of loans have been fully repaid, defaulted, or remain unresolved?
5. Which borrower and loan segments demonstrate better historical repayment performance?

### 7.2 Credit Risk Analysis

1. What is the historical default rate across loans with known outcomes?
2. How do default rates vary across different loan grades?
3. Which loan purposes are associated with higher historical default rates?
4. How do borrower income and debt-to-income ratios relate to loan repayment outcomes?
5. Which borrower segments demonstrate significantly different default rates?
6. How does credit risk vary across loan terms and interest rate ranges?

### 7.3 Predictive Credit Risk Analysis

1. How accurately can historical loan characteristics be used to predict loan defaults?
2. Which machine learning algorithm provides the most suitable predictive performance?
3. Which borrower and loan characteristics contribute most to model predictions?
4. How effectively can the model identify loans that eventually default?
5. What are the limitations of using historical loan data for predicting future defaults?

### 7.4 Management and Business Decision Support

1. Which borrower segments may require closer credit risk monitoring?
2. Which indicators should management monitor to understand changes in portfolio risk?
3. How can historical loan performance support improvements in lending policies?
4. How can predictive analytics complement traditional credit risk assessment?
5. What business recommendations can be derived from the analysis?

The answers to these questions will be developed through SQL analysis, Python-based exploration, statistical methods, predictive modelling, and Power BI dashboards.

## 8. Key Performance Indicators (KPIs)

The CreditScope project will use a set of business and credit risk indicators to evaluate historical loan portfolio performance.

### 8.1 Loan Portfolio KPIs

| KPI | Definition |
|---|---|
| Total Loans | Total number of issued loans. |
| Total Loan Amount | Sum of the original amounts of all issued loans. |
| Average Loan Amount | Average original loan amount. |
| Average Interest Rate | Average interest rate across issued loans. |
| Average Loan Term | Average contractual loan term. |
| Portfolio Composition | Distribution of loans by purpose, grade, term, and borrower characteristics. |

### 8.2 Credit Risk KPIs

| KPI | Definition |
|---|---|
| Defaulted Loans | Number of loans classified as defaulted under the project's target definition. |
| Default Rate | Defaulted loans divided by all loans with known final outcomes. |
| Fully Paid Rate | Fully paid loans divided by all loans with known final outcomes. |
| Average Debt-to-Income Ratio (DTI) | Average borrower debt-to-income ratio, where available. |
| Default Rate by Grade | Historical default rate calculated separately for each loan grade. |
| Default Rate by Purpose | Historical default rate calculated separately for each loan purpose. |

### 8.3 Predictive Modelling KPIs

| KPI | Definition |
|---|---|
| Accuracy | Proportion of all predictions classified correctly. |
| Precision | Proportion of predicted defaults that were actual defaults. |
| Recall | Proportion of actual defaults correctly identified by the model. |
| F1-Score | Harmonic mean of precision and recall. |
| ROC-AUC | Measures the model's ability to distinguish between default and non-default loans across classification thresholds. |
| PR-AUC | Measures the trade-off between precision and recall, particularly useful when default and non-default classes are imbalanced. |

### 8.4 KPI Calculation Principles

The following principles will guide KPI calculations:

- Default rates will only include loans with known final repayment outcomes.
- Loans with unresolved statuses will be excluded from historical default rate calculations.
- The definition of default will be documented before analysis.
- Loan counts and monetary amounts will be checked for consistency.
- KPI calculations will use consistent definitions across SQL analysis and Power BI dashboards.
- Predictive model metrics will be evaluated on data not used during model training.

All KPI definitions are preliminary and may be refined after available fields and loan statuses have been examined.


## 9. Project Scope

### 9.1 In Scope

The following activities are included in the CreditScope project:

**Business Analysis**
- Define the business problem, project objectives, and analytical requirements.
- Identify relevant stakeholders and business questions.
- Define key performance indicators (KPIs).

**Data Understanding and Preparation**
- Identify and evaluate a suitable historical consumer loan dataset.
- Examine data structure, available variables, and data quality.
- Clean and prepare data for analysis.
- Document data limitations and assumptions.

**Database Engineering**
- Design and implement a relational database using Microsoft SQL Server 2022.
- Create appropriate database tables and relationships.
- Import and validate historical loan data.
- Develop SQL queries for business and credit risk analysis.

**Data Analytics**
- Perform exploratory data analysis using Python.
- Analyse loan portfolio characteristics and repayment outcomes.
- Identify patterns and relationships between borrower characteristics and loan defaults.
- Conduct borrower and loan risk segmentation.

**Predictive Modelling**
- Develop machine learning models to estimate the probability of loan default.
- Compare model performance using appropriate evaluation metrics.
- Analyse important predictive factors and model limitations.

**Business Intelligence**
- Develop interactive Power BI dashboards.
- Present key business and credit risk indicators.
- Communicate analytical findings through visualisations and reports.

**Final Reporting**
- Prepare business recommendations based on analytical results.
- Document the methodology, assumptions, and limitations.
- Publish project documentation and selected deliverables on GitHub.

### 9.2 Out of Scope

The following activities are excluded from the project:

- Integration with real banking systems or live financial databases.
- Access to private or confidential customer information.
- Real-time credit risk monitoring.
- Automated loan approval or rejection decisions.
- Production deployment of machine learning models.
- Development of a complete banking or loan management application.
- Regulatory certification or formal validation of a production credit risk model.

### 9.3 Project Assumptions

The project is based on the following assumptions:

- Historical loan data will be obtained from a publicly available dataset.
- The dataset will contain sufficient information to analyse loan characteristics and repayment outcomes.
- Only loans with known final outcomes will be used when calculating historical default rates and developing the initial default prediction model.
- The selected dataset may contain limitations that will be documented during the data understanding phase.
- All analysis will be performed for educational and portfolio demonstration purposes.

### 9.4 Project Limitations

The results of CreditScope will depend on the quality, completeness, and characteristics of the selected historical dataset.

The analysis may not represent the practices or risk characteristics of an actual financial institution.

Predictive model results will demonstrate analytical capabilities but should not be interpreted as a validated production credit risk model or used directly for real lending decisions.
