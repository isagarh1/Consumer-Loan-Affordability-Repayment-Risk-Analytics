# SQL Server Analysis Guide

## Database architecture

Database: `Consumer_Lending_Analytics`

Schemas:
- `staging` — imported source CSV records.
- `clean` — standardized and constrained relational tables.
- `analytics` — reusable analytical objects.

Tables and view:
- `staging.stg_loan_applications`
- `staging.stg_borrower_profiles`
- `clean.loan_applications`
- `clean.borrower_profiles`
- `analytics.vw_loan_borrower_analysis`

The analytical view selects 12 loan attributes and 10 additional borrower attributes using a LEFT JOIN on `borrower_id`, giving one row per loan (601 rows, 22 columns).

## SQL techniques applied

- Database and schema creation.
- Table design with `VARCHAR`, `DATE`, `DECIMAL`, `SMALLINT`, `TINYINT`, `CHAR` and `BIT` types.
- CSV loading through SQL Server Import and Export Wizard.
- `INSERT INTO ... SELECT` for the clean layer.
- Primary-key and foreign-key constraints.
- `LTRIM`, `RTRIM` and `UPPER` for basic text standardization.
- `JOIN`, `GROUP BY`, `CASE`, `COUNT`, `SUM`, `AVG`, `COUNT(DISTINCT)`, `NULLIF` and `CONVERT`.
- CTEs for borrower-level summarisation and analytical grouping.
- `DATEFROMPARTS`, `YEAR` and `MONTH` for monthly origination grouping.
- Window aggregation for distribution shares.
- `CREATE OR ALTER VIEW` for reusable integrated data.

## SQL analysis coverage

The supplied `All Business Analysis.sql` contains queries for Q1–Q7 and the credit-score concentration component of Q8. The Q8 financial-concentration objective reuses the relevant segment output from Q2, Q3 and Q4 and adds share-of-total-defaulted-principal where calculated.

## Important SQL review before publishing

The uploaded SQL file still contains some percentage expressions that use integer arithmetic. Verify and update every affected expression to multiply by `100.0` before division. In the uploaded file, review at least:

- Q2 credit-score default share: expression uses `* 100 / ...`.
- Q3 DTI default share in the final SELECT: expression uses `* 100 / ...`.
- Q4 loan-purpose default share: expression uses `* 100 / ...`.
- Q6 single-vs-repeat default share: expression uses integer arithmetic in the final SELECT.

Use the pattern:

```sql
CONVERT(DECIMAL(10,2),
    numerator * 100.0 / NULLIF(denominator, 0)
) AS percentage_value
```

Multiplying by `100.0` ensures decimal arithmetic is used before conversion; `CONVERT` applied after integer division cannot recover the fractional part already lost.

Also review the section comment above the monthly origination query: that query is Q7, not Q8. Use the Q7 business-question label to keep script documentation aligned with the project register.

## Execution note

The SQL file should be reviewed and executed against the project's own SQL Server database before publication. Do not publish server names, credentials or local connection details.
