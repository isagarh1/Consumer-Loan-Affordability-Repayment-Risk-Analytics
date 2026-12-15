# Python Data Analytics — Findings

## Scope and tools

The Python phase was limited to data analytics; predictive modelling and machine learning were excluded. The supplied notebook imports Pandas, NumPy, Matplotlib and Seaborn. It loads the integrated SQL export using:

```python
df = pd.read_csv("vw_loan_borrower_analysis.csv")
```

The notebook therefore expects the exported CSV in the notebook working directory. It does not implement a live SQLAlchemy/PyODBC connection.

## Data checks

The notebook checks DataFrame shape, data types, duplicate loan IDs, unique loan IDs and unique borrowers. Financial validation was also performed during the project. The DTI validation formula must use `existing_monthly_debt` (not `dti_ratio`) plus `monthly_payment`, divided by monthly income.

## Descriptive statistics

The following values were calculated for 601 loan rows:

| Variable | Mean | Median | Standard deviation | Minimum | 25th percentile | 75th percentile | Maximum |
|---|---:|---:|---:|---:|---:|---:|---:|
| Loan amount | 22,148.25 | 20,400.00 | 13,215.26 | 2,000.00 | 10,900.00 | 32,700.00 | 49,800.00 |
| Monthly payment | 948.34 | 684.87 | 864.96 | 44.14 | 359.86 | 1,165.20 | 4,262.69 |
| Interest rate | 10.64 | 10.54 | 2.25 | 5.86 | 8.94 | 12.33 | 15.86 |
| DTI | 49.68 | 48.10 | 24.11 | 7.60 | 32.20 | 62.40 | 177.40 |
| Annual income | 65,056.51 | 59,967.00 | 29,217.56 | 12,549.00 | 43,022.00 | 81,309.00 | 157,047.00 |
| Existing monthly debt | 1,624.18 | 1,316.00 | 1,124.97 | 124.00 | 791.00 | 2,207.00 | 6,130.00 |
| Credit score | 705.75 | 707.00 | 98.22 | 528.00 | 617.00 | 796.00 | 850.00 |

## Mode results

At the loan-record level, the most frequent categories were:
- Loan status: Current.
- Loan purpose: Home Improvement.
- Employment status: Full-Time.

Because borrower attributes are repeated for borrowers with multiple loans, the employment-status mode from the integrated 601-row file is loan-record-weighted, not a count of unique borrowers.

## Distribution visualisations

Histograms were created for:
- Loan amount — positively skewed; mean (22,148.25) exceeds median (20,400).
- Annual income — positively skewed; mean (65,056.51) exceeds median (59,967).
- Credit score — observed range 528–850; mean (705.75) is close to median (707). The histogram showed a visible concentration near the upper score boundary.

These are visual descriptions, not outlier-removal decisions. No rows were removed as a result of the histograms.

## Relationship analysis

| Variables | Pearson correlation | Interpretation |
|---|---:|---|
| Annual income vs loan amount | +0.27 | Weak positive linear association |
| Credit score vs interest rate | -0.76 | Strong negative linear association |

Business interpretation:
- Higher annual income is associated with somewhat larger loans, but the relationship is weak and loan amounts are widely dispersed.
- Higher credit scores are associated with lower interest rates in the supplied records. This is consistent with a pricing / creditworthiness relationship in the data, but correlation does not show that credit score alone determines the interest rate.

## Grain and interpretation caution

The Python notebook runs calculations on the 601-row integrated loan-level dataset. Borrower-level attributes such as annual income and credit score repeat for repeat borrowers. Therefore, these statistics and correlations are loan-record-weighted. An analysis equally weighted by borrower would require deduplicating to one row per borrower or explicitly aggregating at borrower level.
