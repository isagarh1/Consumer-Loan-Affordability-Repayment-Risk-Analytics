# Business Questions and KPI Definitions

The project uses eight business questions. KPI calculations are intended to be consistent across SQL, Python and Power BI.

## Q1 — Overall Consumer Loan Portfolio Performance

**Question:** What is the overall performance and composition of the consumer loan portfolio?

KPIs:
- Total loans = distinct count of `loan_id`.
- Unique borrowers = distinct count of `borrower_id`.
- Total originated principal = sum of `loan_amount`.
- Average loan amount = total originated principal / total loans.
- Recorded default share = default-labelled loans / total loans × 100.
- Recorded late share = loans with `loan_status = 'Late'` / total loans × 100.
- Paid-off loans = count where `loan_status = 'Paid Off'`.
- Defaulted original principal = sum of `loan_amount` where `defaulted = 1`.

## Q2 — Creditworthiness and Recorded Defaults

**Question:** How do credit scores relate to loan defaults?

Credit-score bands:
- Below 580
- 580–669
- 670–739
- 740–799
- 800+

KPIs: loan count, unique borrowers, defaulted loans, recorded default share and defaulted original principal by score band.

## Q3 — Borrower Affordability

**Question:** How does borrower affordability relate to loan default outcomes?

DTI formula validated in the source data:

`DTI = (existing_monthly_debt + monthly_payment) / (annual_income / 12) × 100`

DTI bands:
- Below 30%
- 30–39.99%
- 40–49.99%
- 50–59.99%
- 60–99.99%
- 100%+

KPIs: loan count, unique borrowers, average DTI, defaulted loans, recorded default share and defaulted original principal by DTI band.

## Q4 — Loan Structure and Repayment Risk

**Question:** Which loan purposes and repayment terms have higher recorded default shares?

Analyze both `loan_purpose` and `term_months`.

KPIs: loan count, unique borrowers, defaulted loans, recorded default share, average interest rate, average loan amount and defaulted original principal.

## Q5 — Borrower Employment Profile

**Question:** How do recorded loan default outcomes vary across borrower employment statuses?

The final retained dimension is `employment_status` only. Age, education, home ownership, annual-income segmentation, years employed and dependents were considered but excluded from the final Q5 analysis because they did not add sufficient actionable value to the agreed scope. Annual income remains part of the affordability analysis in Q3.

KPIs: loan count, unique borrowers, defaulted loans, recorded default share and defaulted original principal by employment status.

## Q6 — Repeat Borrowing Behaviour

**Question:** Do repeat borrowers have different default patterns compared with borrowers who have taken only one loan?

Definitions:
- Single-loan borrower: borrower with exactly one loan record.
- Repeat borrower: borrower with more than one loan record.

KPIs: borrower count by type, total loans, defaulted loans, loan-level default share and defaulted original principal. The implemented SQL comparison calculates loan-level default share. This is different from the percentage of borrowers with at least one default; do not label the loan-level metric as borrower-level ever-default rate.

## Q7 — Loan Origination Trends

**Question:** How have loan originations and recorded loan-status composition varied over time?

KPIs by application month: total loans, unique borrowers, originated principal, average loan amount, counts by recorded status and recorded default share.

## Q8 — Defaulted Principal Concentration

**Question:** Where is the portfolio's original principal concentrated among default-labelled loans?

Reuse the segmentation outputs from Q2, Q3 and Q4 rather than repeating the same default-rate analysis. For each segment calculate:

- Defaulted original principal = sum of original `loan_amount` where `defaulted = 1`.
- Share of total defaulted original principal = segment defaulted original principal / total defaulted original principal across all loans × 100.

The denominator from the supplied dataset is **3,295,300**. Analyze concentration by credit-score band, DTI band, loan purpose and loan term.

## KPI interpretation rules

- Recorded default share is an observed status proportion within the supplied dataset; it is not lifetime probability of default.
- Defaulted original principal is original loan principal associated with default-labelled records; it is not outstanding exposure or actual loss.
- Use `100.0` (not integer `100`) in SQL percentage calculations to avoid integer division.
- Repeated borrower attributes appear on multiple loan rows in the integrated view. Statistics calculated on the 601-row view are loan-record-weighted unless explicitly aggregated first to borrower level.
