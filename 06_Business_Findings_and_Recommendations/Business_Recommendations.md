# Business Recommendations

The following recommendations are limited to the observed patterns in the supplied dataset. They are case-study recommendations for further review, not validated underwriting rules.

## 1. Strengthen monitoring of lower credit-score segments

**Evidence:** The below-580 credit-score band had the highest recorded default share at 43.24%. The 580–669 band contributed the largest share of defaulted original principal (39.77%).

**Recommendation:** Review creditworthiness assessment and portfolio monitoring for lower-score segments. Monitor both default frequency and original-principal concentration because the segment with the highest rate is not necessarily the segment with the highest principal contribution.

## 2. Add enhanced affordability review for high-DTI records

**Evidence:** The 60–99.99% DTI band had a recorded default share of 36.00% and contributed 49.61% of defaulted original principal. The 100%+ band had 22 loans and a 36.36% recorded default share. The dataset also contains five loans where scheduled monthly payment alone exceeds reported monthly income.

**Recommendation:** Flag high-DTI and extreme-affordability records for additional verification of income, existing obligations and scheduled payments. Do not treat the segment percentages as universal underwriting cut-offs.

## 3. Investigate repayment patterns for shorter-tenure loans

**Evidence:** 12-month loans had the highest recorded default share (31.36%) among the five repayment terms and contributed 26.52% of defaulted original principal.

**Recommendation:** Review affordability and repayment patterns for the 12-month segment. Do not assume shorter tenure causes default; assess loan size, borrower profile and other factors before changing product terms.

## 4. Improve status and delinquency data consistency

**Evidence:** 31 loans were recorded as Late while `days_delinquent` was zero.

**Recommendation:** Clarify the business definition, effective date and update process for loan status and delinquency duration. Add a recurring validation rule to flag these combinations for review while preserving the source values until the definitions are confirmed.

## Guardrails

- Do not describe defaulted original principal as actual loss.
- Do not infer causation from the observed segment differences or correlations.
- Do not use demographic attributes as lending decision rules without a legally appropriate and fairness-reviewed basis.
- The findings are from a small, finite dataset with unknown provenance and incomplete performance history.
