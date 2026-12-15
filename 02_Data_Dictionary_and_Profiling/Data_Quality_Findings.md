# Data Dictionary and Data Quality Findings

## Source files and grain

| File | Grain | Rows | Columns |
|---|---|---:|---:|
| `loan_applications.csv` | One record per loan | 601 | 12 |
| `borrower_profiles.csv` | One record per borrower | 500 | 11 |
| Combined source columns | 23 source column occurrences; `borrower_id` shared | — | 22 distinct integrated columns |

The integrated dataset has 601 rows and 22 columns. `borrower_profiles.borrower_id` is the borrower key, while `loan_applications.borrower_id` references it. One borrower can have multiple loans.

## Relationship validation

| Check | Result |
|---|---:|
| Loan records | 601 |
| Borrower profiles | 500 |
| Unique loan IDs | 601 |
| Unique borrower IDs | 500 |
| Loan records matched to borrower | 601 / 601 |
| Unmatched loan borrower IDs | 0 |
| Unused borrower profiles | 0 |
| Single-loan borrowers | 399 |
| Repeat borrowers | 101 |

## Completeness and uniqueness

The Phase 1 workbook reports no missing or blank source cells across the 1,101 source records and no duplicate primary keys. No missing-value imputation was required for the supplied source snapshot.

## Financial validation

| Validation | Records evaluated | Result |
|---|---:|---|
| Scheduled monthly payment / amortization | 601 | 601 passed within 0.01 rounding tolerance |
| DTI calculation | 601 | 601 passed within 0.05 percentage-point tolerance |
| `defaulted` vs `loan_status` | 601 | Exact consistency |

The amortization validation treated `interest_rate` as an annual rate divided by 12; this is an assumption used for the check, not a source-confirmed APR definition. DTI was validated as `(existing monthly debt + monthly payment) / monthly income × 100`.

## Review items retained in the source data

| Review item | Count | Treatment |
|---|---:|---|
| Loan status Late while days delinquent = 0 | 31 | Retained; status/snapshot definition requires clarification |
| DTI above 100% | 22 | Retained; affordability review segment |
| Monthly payment exceeds reported monthly income | 5 | Retained; severe affordability observations, not automatically invalid |

The 31 Late / zero-days records are a potential semantic inconsistency, but cannot be conclusively labelled erroneous without the source's status and observation-date definitions. The DTI values above 100% can represent genuine affordability pressure and were not removed.

## Additional screening checks recorded in the workbook

- Age is at least 18 and years employed does not exceed age for all 500 borrower records.
- Annual income is positive and existing monthly debt is non-negative for all 500 borrower records.
- Credit scores fall between 300 and 850 for all 500 borrower records; the scoring model is not identified.
- Loan amount, term, interest rate and days delinquent pass the configured non-negative / positive value screens for all 601 loan records.

## Important modelling note

`defaulted` is exactly 1 when `loan_status = 'Default'`, and 0 otherwise. These fields encode the same recorded outcome. `days_delinquent` is also an outcome-related field. They should not be treated as independent predictors of default in any future modelling exercise.

## Source definitions requiring clarification

- Currency is not specified for loan amount, income, existing debt or monthly payment.
- `years_employed` is not defined as total career experience or tenure with the current employer.
- The credit-score model is not identified.
- The 30 two-character state codes resemble US postal abbreviations, but country is not explicitly confirmed.
- Data provenance and whether the records are simulated or actual transactions are not established.
