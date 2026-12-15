# Technical Methodology

## End-to-end workflow

### Phase 1 — Excel Data Dictionary and Data Profiling

- Profiled `loan_applications.csv` (601 rows, 12 columns) and `borrower_profiles.csv` (500 rows, 11 columns).
- Documented all 23 source column occurrences and their analytical meaning.
- Identified `borrower_id` as the shared relationship key.
- Used Power Query to perform a Left Outer merge for the integrated 601-row, 22-distinct-column dataset.
- Checked completeness, key uniqueness, referential integrity, distributions, financial calculations and source exceptions.
- Preserved original source records.

### Phase 2 — SQL Server Data Engineering

- Created database `Consumer_Lending_Analytics`.
- Created `staging`, `clean` and `analytics` schemas.
- Imported both original CSV files separately into staging.
- Created clean borrower and loan tables with a borrower primary key, loan primary key and loan-to-borrower foreign key.
- Loaded the clean tables using `INSERT INTO ... SELECT`, applying basic trimming and state-code standardization.
- Audited row counts, keys, referential integrity, financial calculations and documented exceptions.
- Created `analytics.vw_loan_borrower_analysis` as a LEFT JOIN of the clean loan and borrower tables on `borrower_id`.

### Phase 3 — SQL Business Analysis

Used SQL aggregation, CASE-based segmentation, CTEs, joins, conditional aggregation, date grouping and percentage calculations to address Q1–Q8. Q8 reused Q2–Q4 segment outputs to calculate each segment's share of total defaulted original principal.

### Phase 4 — Python Data Analytics

Exported the SQL analytical view to CSV and loaded it into Pandas. Performed dataset checks, descriptive statistics, mode calculations, histograms and scatter plots with Pearson correlations. Machine learning and predictive modelling were intentionally excluded.

### Phase 5 — Power BI Development

- Imported the separate clean loan and borrower tables.
- Prepared the tables in Power Query, removing the nested-table column from the borrower query rather than expanding it.
- Built `Fact_Loan`, `Dim_Borrower` and `Dim_Date` model tables.
- Created one-to-many relationships from dimensions to the loan fact.
- Marked the date table.
- Created 10 DAX measures for portfolio volume, principal, average loan amount, status counts and defaulted-principal metrics.
- Created credit-score and DTI band calculated columns, sort columns and borrower-type classification.
- Built two report pages with KPI cards, loan-status and origination reporting, risk segmentation charts and slicers.

### Phase 6 — Business Recommendations

Prepared four recommendations focused on lower credit-score monitoring, high-DTI affordability review, shorter-tenure investigation and status/delinquency data consistency.

## Tools

Excel, Power Query, SQL Server Management Studio, SQL Server, Python, Pandas, NumPy, Matplotlib, Seaborn and Power BI Desktop.

## Reproducibility notes

- The Python notebook expects `vw_loan_borrower_analysis.csv` in its working directory.
- The Power BI PBIX should be refreshed using the project user's own local database connection settings.
- Do not store passwords, connection credentials, private server names or machine-specific absolute file paths in the repository.
