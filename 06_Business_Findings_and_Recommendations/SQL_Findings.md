# SQL Business Analysis — Findings

All amounts are original principal or other financial values in **unidentified dataset currency units**. “Recorded default share” refers to default-labelled loans divided by loans in the relevant segment; it is not lifetime probability of default.

## Q1 — Overall portfolio performance

| KPI | Result |
|---|---:|
| Total loans | 601 |
| Unique borrowers | 500 |
| Total originated principal | 13,311,100 |
| Average loan amount | 22,148.25 |
| Default-labelled loans | 146 |
| Recorded default share | 24.29% |
| Late loans | 103 |
| Recorded late share | 17.14% |
| Paid-off loans | 113 |
| Defaulted original principal | 3,295,300 |
| Defaulted principal share | 24.76% |

Loan status mix: Current 239 (39.77%), Default 146 (24.29%), Late 103 (17.14%), Paid Off 113 (18.80%). Home Improvement had the highest originated principal by purpose (from the portfolio-purpose analysis), but that is different from defaulted-principal concentration.

## Q2 — Credit score and recorded defaults

| Credit score band | Loans | Defaults | Default share | Defaulted original principal | Share of defaulted principal |
|---|---:|---:|---:|---:|---:|
| Below 580 | 74 | 32 | 43.24% | 736,200 | 22.34% |
| 580–669 | 158 | 57 | 36.08% | 1,310,400 | 39.77% |
| 670–739 | 120 | 25 | 20.83% | 546,400 | 16.58% |
| 740–799 | 106 | 11 | 10.38% | 239,700 | 7.27% |
| 800+ | 143 | 21 | 14.69% | 462,600 | 14.04% |

The below-580 band had the highest recorded default share. The 580–669 band contributed the largest share of total defaulted original principal. These answer different questions: default frequency versus principal concentration.

## Q3 — DTI and affordability

| DTI band | Loans | Defaults | Default share | Average DTI | Defaulted original principal | Share of defaulted principal |
|---|---:|---:|---:|---:|---:|---:|
| Below 30% | 126 | 18 | 14.29% | 21.73% | 256,700 | 7.79% |
| 30–39.99% | 107 | 12 | 11.21% | 34.98% | 176,600 | 5.36% |
| 40–49.99% | 97 | 23 | 23.71% | 45.65% | 420,500 | 12.76% |
| 50–59.99% | 99 | 31 | 31.31% | 54.86% | 547,700 | 16.62% |
| 60–99.99% | 150 | 54 | 36.00% | 72.09% | 1,634,700 | 49.61% |
| 100%+ | 22 | 8 | 36.36% | 122.86% | 259,100 | 7.86% |

The 60–99.99% DTI band held the largest share of defaulted original principal (49.61%) and contained 150 loans. The 100%+ band had the highest observed default share (36.36%) but only 22 loans. The 30–39.99% band had a lower default share than the below-30% band, so the observed pattern is not strictly monotonic.

## Q4 — Loan purpose and repayment term

### By loan purpose

| Loan purpose | Loans | Defaults | Default share | Defaulted original principal |
|---|---:|---:|---:|---:|
| Auto Loan | 59 | 16 | 27.12% | 362,300 |
| Business Loan | 58 | 14 | 24.14% | 229,700 |
| Debt Consolidation | 51 | 11 | 21.57% | 319,400 |
| Education | 53 | 12 | 22.64% | 350,200 |
| Home Improvement | 70 | 20 | 28.57% | 383,000 |
| Major Purchase | 68 | 15 | 22.06% | 242,700 |
| Medical Expenses | 68 | 14 | 20.59% | 425,900 |
| Moving | 56 | 12 | 21.43% | 263,700 |
| Vacation | 62 | 14 | 22.58% | 340,300 |
| Wedding | 56 | 18 | 32.14% | 378,100 |

Wedding loans had the highest recorded default share (32.14%). Medical Expenses had the largest defaulted original principal by purpose (425,900). The highest rate and highest principal segment are not the same.

### By loan term

| Term | Loans | Defaults | Default share | Defaulted original principal | Share of defaulted principal |
|---|---:|---:|---:|---:|---:|
| 12 months | 118 | 37 | 31.36% | 874,000 | 26.52% |
| 24 months | 110 | 23 | 20.91% | 527,600 | 16.01% |
| 36 months | 118 | 22 | 18.64% | 500,300 | 15.18% |
| 48 months | 137 | 37 | 27.01% | 738,000 | 22.40% |
| 60 months | 118 | 27 | 22.88% | 655,400 | 19.89% |

12-month loans had the highest recorded default share (31.36%) and the highest defaulted original principal (874,000). The pattern does not increase monotonically with term.

## Q5 — Employment status

| Employment status | Loans | Defaults | Default share | Defaulted original principal |
|---|---:|---:|---:|---:|
| Contract | 66 | 15 | 22.73% | 308,800 |
| Full-Time | 305 | 73 | 23.93% | 1,714,300 |
| Part-Time | 65 | 18 | 27.69% | 321,500 |
| Retired | 60 | 14 | 23.33% | 306,500 |
| Self-Employed | 105 | 26 | 24.76% | 644,200 |

The range is relatively narrow (22.73% to 27.69%). The analysis did not indicate strong differentiation by employment status alone. Full-Time had the largest defaulted principal, alongside the largest loan count.

## Q6 — Single-loan vs repeat borrowers

| Borrower type | Borrowers | Loans | Defaulted loans | Loan-level default share | Defaulted original principal |
|---|---:|---:|---:|---:|---:|
| Single-loan | 399 | 399 | 104 | 26.07% | 2,328,100 |
| Repeat | 101 | 202 | 42 | 20.79% | 967,200 |

Repeat borrowers had a lower loan-level default share in this dataset. This does not establish that repeat borrowing improves repayment behaviour. The implemented query compares loan-level shares, not the proportion of borrowers who ever defaulted.

## Q7 — Monthly loan origination trends

The source dates range from 2 January 2024 to 29 June 2025 (18 calendar months represented).

- Highest monthly originations: June 2024, 53 loans.
- Lowest monthly originations: September 2024, 19 loans.
- Highest monthly originated principal: June 2024, 1,072,200.
- Highest recorded default share by origination month: June 2024, 35.85% (19 of 53 loans).
- Lowest recorded default share by origination month: September 2024, 10.53% (2 of 19 loans).

These are observed statuses grouped by application month. Without a common observation date and loan performance history, this is not a time-adjusted vintage default analysis.

## Q8 — Defaulted original principal concentration

The total defaulted original principal is **3,295,300**.

### Credit score

The 580–669 band contributed 1,310,400, or 39.77% of all defaulted original principal.

### DTI

The 60–99.99% band contributed 1,634,700, or 49.61% of all defaulted original principal.

### Loan purpose

Medical Expenses contributed 425,900, or 12.92% of all defaulted original principal. Home Improvement contributed 383,000 (11.62%) and Wedding contributed 378,100 (11.47%).

### Loan term

12-month loans contributed 874,000, or 26.52% of all defaulted original principal; 48-month loans contributed 738,000 (22.40%).

Q8 reuses the segmentation work from Q2–Q4 and emphasizes principal contribution rather than repeating only the default-rate comparisons.
