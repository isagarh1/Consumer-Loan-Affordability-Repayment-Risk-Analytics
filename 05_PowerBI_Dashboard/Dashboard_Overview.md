# Power BI Dashboard Overview

## Report pages

The supplied PBIX contains two report pages:

1. **01 - Portfolio Overview**
2. **Consumer Analytics** (the page used for borrower affordability and repayment-risk visuals)

## Model design

The implemented conceptual model contains:
- `Fact_Loan` — loan-level records, one row per loan (601 records).
- `Dim_Borrower` — borrower profile attributes (500 unique borrowers).
- `Dim_Date` — application date calendar related to loan application dates.

Expected relationships are one-to-many from `Dim_Borrower` to `Fact_Loan` on `borrower_id` and from `Dim_Date` to `Fact_Loan` on the application date. Dimension filters should flow to the fact table using single-direction relationships unless a specific reporting requirement justifies otherwise.

## DAX measures created

- Total Loans
- Total Borrowers
- Total Originated Principal
- Average Loan Amount
- Defaulted Loans
- Recorded Default Share
- Late Loans
- Paid Off Loans
- Defaulted Original Principal
- Defaulted Principal Share

## Calculated segmentation fields

- Credit Score Band: Below 580, 580–669, 670–739, 740–799, 800+.
- DTI Band: Below 30%, 30–39.99%, 40–49.99%, 50–59.99%, 60–99.99%, 100%+.
- Borrower Type: Single-loan Borrower or Repeat Borrower, based on total loan count per borrower.
- Sort-order columns are used to keep credit-score and DTI bands in logical numerical order.

## Page 1 — Portfolio Overview

Designed to communicate total loans, unique borrowers, originated principal, average loan amount, recorded default share and defaulted original principal, alongside loan-status composition, monthly originations, monthly principal and loan-purpose portfolio distribution. Year and loan-purpose slicers support report exploration.

## Page 2 — Borrower Affordability & Repayment Risk

The second page includes KPI cards and visuals for recorded default share by credit-score band, recorded default share by DTI band, defaulted original principal by loan purpose, single vs repeat borrower comparison and recorded default share by loan term. Slicers include year, credit-score band, DTI band and employment status.

## Measure interpretation

- Recorded Default Share is a loan-level share of records with `loan_status = 'Default'`.
- Defaulted Original Principal sums original loan amounts for default-labelled records. It is not outstanding balance or actual loss.
- Average DTI is a percentage-point value in the source. If displayed as a formatted percentage in Power BI, use a custom format that does not multiply the stored value by 100 again (for example `0.00\\%`).
- Currency symbols should not be added because the source currency is not identified.

## Publication check

Before publishing the PBIX, confirm whether the file embeds the dataset, remove credentials and local paths, and ensure that sharing the underlying data is permitted. Add the two final page screenshots to `Dashboard_Screenshots/`.
