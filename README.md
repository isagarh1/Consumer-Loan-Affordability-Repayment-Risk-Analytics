# Consumer Lending Portfolio & Risk Analytics

An end-to-end consumer lending analytics case study using Excel, SQL Server, Python and Power BI. The project examines portfolio composition, borrower affordability, recorded repayment outcomes and concentrations of original principal associated with default-labelled loans.

> **Data note:** The supplied files do not establish that the records are from a real lender. This repository presents the work as a consumer-lending analytics case study. Financial amounts are shown in dataset currency units because the source does not identify a currency.

## Business problem

A consumer lending institution wants to understand the financial profile of its borrowers and identify concentrations of repayment risk across its loan portfolio. By combining loan application records with borrower profiles, the analysis evaluates credit score, debt-to-income ratio (DTI), loan characteristics, employment status and repeat borrowing alongside recorded loan-status outcomes. The goal is to support portfolio monitoring, affordability review and evidence-based risk-management discussions.

## Project objectives

- Establish a documented and validated analytical dataset.
- Build a structured SQL Server database with staging, clean and analytics layers.
- Answer eight business questions using SQL.
- Use Python for data validation, descriptive statistics, exploratory visualisation and selected relationship analysis.
- Develop a two-page Power BI report for portfolio and borrower-risk monitoring.
- Translate the observed patterns into appropriately qualified business recommendations.

## Dataset overview

| Source file | Grain | Records | Columns |
|---|---|---:|---:|
| `loan_applications.csv` | One row per loan | 601 | 12 |
| `borrower_profiles.csv` | One row per borrower | 500 | 11 |
| Integrated analytical view | One row per loan, with borrower attributes | 601 | 22 |

The tables are linked by `borrower_id` in a one-to-many relationship: one borrower can have multiple loan records. All 601 loan records matched to a borrower profile in the supplied source snapshot.

The source files contain 23 column occurrences in total. The integrated dataset has 22 distinct columns because `borrower_id` is shared by both source tables.

## Tools and technologies

- **Excel / Power Query:** data dictionary, data profiling, source-table merge and initial validation.
- **SQL Server / SSMS:** database architecture, staging and clean tables, keys, data validation, analytical view and business-question queries.
- **Python:** Pandas, NumPy, Matplotlib and Seaborn for validation, descriptive statistics, histograms, scatter plots and Pearson correlation.
- **Power BI:** data modelling, DAX measures, calculated columns, slicers and interactive reporting.

## Business questions

1. What is the overall performance and composition of the consumer loan portfolio?
2. How do credit scores relate to loan defaults?
3. How does borrower affordability relate to loan default outcomes?
4. Which loan purposes and repayment terms have higher recorded default shares?
5. How do recorded loan default outcomes vary across borrower employment statuses?
6. Do repeat borrowers have different default patterns compared with borrowers who have taken only one loan?
7. How have loan originations and recorded loan-status composition varied over time?
8. Where is the portfolio's original principal concentrated among default-labelled loans?

Detailed definitions and KPI formulas are in [`Business_Questions_and_KPIs.md`](01_Business_Understanding/Business_Questions_and_KPIs.md).

## Methodology

1. **Excel profiling:** documented all 23 source columns, profiled both tables, checked keys and relationships, validated financial calculations and recorded exceptions.
2. **SQL engineering:** created `Consumer_Lending_Analytics` with `staging`, `clean` and `analytics` schemas; loaded the original CSVs separately; populated constrained clean tables; created `analytics.vw_loan_borrower_analysis` using a LEFT JOIN on `borrower_id`.
3. **SQL analysis:** answered the eight business questions through aggregations, segmentation, date grouping, CTEs and conditional calculations.
4. **Python analytics:** imported the SQL analytical view via CSV because Windows Application Control blocked the PyODBC extension on the development machine; validated data, calculated descriptive statistics, plotted distributions and explored two numerical relationships.
5. **Power BI:** built a model using `Fact_Loan`, `Dim_Borrower` and `Dim_Date`, created reusable DAX measures and developed two report pages.

## Selected findings

All percentages below are descriptive shares of the supplied loan records, not lifetime probabilities of default.

- 601 loans across 500 borrowers; total original principal was **13,311,100** dataset currency units.
- 146 loans were labelled Default, a recorded default share of **24.29%**.
- Original principal associated with default-labelled loans was **3,295,300**, or **24.76%** of total original principal. This is not actual credit loss.
- The below-580 credit-score band had the highest recorded default share (**43.24%**); the 580–669 band contributed the largest share of defaulted original principal (**39.77%**).
- The 60–99.99% DTI band contained 150 loans and had a recorded default share of **36.00%**; the 100%+ band had 22 loans and a recorded default share of **36.36%**.
- The 12-month loan term had the highest recorded default share among the five terms (**31.36%**).
- The credit-score / interest-rate Pearson correlation was **-0.76**; annual-income / loan-amount correlation was **+0.27**. Correlation does not establish causation.

See [`SQL_Findings.md`](06_Business_Findings_and_Recommendations/SQL_Findings.md) and [`Python_Findings.md`](06_Business_Findings_and_Recommendations/Python_Findings.md) for full results and qualifications.

## Power BI report

The Power BI report contains two pages:

- **01 - Portfolio Overview:** portfolio KPIs, status mix, monthly origination activity, originated principal and loan-purpose analysis.
- **Consumer Analytics:** borrower affordability and repayment-risk analysis, including credit-score bands, DTI bands, defaulted original principal by purpose, borrower type and loan term.

The PBIX and dashboard screenshots should be placed in `05_PowerBI_Dashboard/` after confirming that the dataset may be redistributed and reviewing whether the PBIX embeds source data.

## Repository structure

```text
consumer-lending-portfolio-risk-analytics/
├── README.md
├── 01_Business_Understanding/
├── 02_Data_Dictionary_and_Profiling/
├── 03_SQL_Analysis/
├── 04_Python_Analysis/
├── 05_PowerBI_Dashboard/
│   └── Dashboard_Screenshots/
├── 06_Business_Findings_and_Recommendations/
└── 07_Technical_Documentation/
```

## Reproduction notes

1. Create a SQL Server database named `Consumer_Lending_Analytics`.
2. Create `staging`, `clean` and `analytics` schemas.
3. Load the two original CSV files separately into staging tables.
4. Populate the clean tables and create `analytics.vw_loan_borrower_analysis`.
5. Run the SQL business-analysis script.
6. Export the analytical view to `vw_loan_borrower_analysis.csv` and place it beside the Python notebook, or update the notebook path accordingly.
7. Open the PBIX in Power BI Desktop and refresh using your own local connection settings.

Do not commit credentials, local server names, virtual environments or confidential source data.

## Assumptions and limitations

- The source does not identify the currency of loan amounts, income, debt or payments.
- Data provenance and whether the records represent actual transactions are not established.
- No common observation date, repayment transaction history, outstanding principal or recovery amounts are provided.
- `defaulted` exactly encodes whether `loan_status` is `Default`; `loan_status` and `days_delinquent` contain outcome information.
- 31 records are labelled Late while `days_delinquent` is zero; 22 loans have DTI above 100%; five have a scheduled monthly payment above reported monthly income. These were retained and documented, not automatically corrected or deleted.
- The work is descriptive and exploratory. It does not calculate actual loss, PD, LGD, EAD, ECL, approval rates, vintage default rates or production lending recommendations.

See [`Assumptions_and_Limitations.md`](07_Technical_Documentation/Assumptions_and_Limitations.md).
