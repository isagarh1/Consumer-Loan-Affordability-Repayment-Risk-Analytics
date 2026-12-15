# Assumptions and Limitations

## Data provenance

The supplied files do not identify a lender, data collection process or whether the records are actual or simulated. The project must be presented as a consumer-lending analytics case study, not as analysis of a named real financial institution.

## Currency and financial definitions

- Currency is not specified. Financial amounts are therefore expressed in dataset currency units, without a currency symbol.
- `interest_rate` is recorded as a percentage value. The amortization validation treated it as an annual rate divided by 12; the source does not explicitly identify APR or its compounding convention.
- `monthly_payment` is treated as the scheduled monthly loan payment.
- The supplied DTI was validated as `(existing_monthly_debt + monthly_payment) / (annual_income / 12) × 100`. This is a loan-level ratio including the scheduled payment, not a strictly pre-loan DTI measure.

## Observation and outcome limitations

- No common observation / snapshot date is supplied.
- No instalment transaction history, payment dates, arrears roll-forward, outstanding balance, recovery or write-off information is provided.
- Consequently, the data does not support reliable vintage default rates, delinquency roll rates, outstanding exposure, exposure at default (EAD), loss given default (LGD), expected credit loss (ECL) or actual net credit loss.
- `defaulted` exactly matches `loan_status = 'Default'`. `loan_status` and `days_delinquent` contain outcome information and should not be used as predictors of default.
- Monthly comparisons group current recorded status by application month. They do not show how status changed through time.

## Data quality observations

- 31 records are labelled Late with zero days delinquent. These were retained pending clarification of status and snapshot definitions.
- 22 loans have DTI above 100%; these were retained as affordability observations, not automatically treated as invalid.
- Five scheduled monthly payments exceed reported monthly income; these were retained for review.
- The above groups may overlap and must not be added as if they were mutually exclusive populations.

## Grain and weighting

The integrated analysis table has one row per loan. Borrower attributes repeat when a borrower has multiple loans. Any statistic calculated directly on the 601-row integrated view is loan-record-weighted unless data is first deduplicated or aggregated to borrower level. Unique-borrower counts within separate segments can overlap when a borrower has loans in more than one segment.

## Segment interpretation and fairness

Credit-score and DTI bands are project-defined analytical segments, not universal lender thresholds. Age and other demographic fields were not retained in the final Q5 analysis. Observed segment differences are descriptive and should not be used as sole grounds for individual credit decisions.

## Statistical interpretation

- Pearson correlation measures linear association, not causation.
- The Python correlation calculations were made on the loan-level integrated dataset and therefore weight repeat borrowers more than once.
- No hypothesis testing, confidence intervals, predictive modelling or machine learning was included in the completed Python scope.
- Segment percentages with small counts, such as the 22 loans with DTI above 100%, should be interpreted cautiously.
