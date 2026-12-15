# Python Data Analytics Guide

## Scope

The Python phase is intentionally limited to data analytics. Predictive modelling, machine learning algorithms, model training and model evaluation are excluded.

## Data source and loading method

The SQL analytical view `analytics.vw_loan_borrower_analysis` was exported from SQL Server to CSV and loaded into Pandas. This was used because Windows Application Control blocked the compiled PyODBC extension on the development machine. The notebook reads:

```python
df = pd.read_csv("vw_loan_borrower_analysis.csv")
```

The CSV must be placed in the notebook's working directory or the file path should be updated.

## Libraries used

- pandas
- numpy
- matplotlib.pyplot
- seaborn (imported in the notebook; the saved notebook's visualisations use Matplotlib directly)

## Analysis performed

1. Dataset shape, row/column count and data types.
2. Duplicate loan ID count, unique loan count and unique borrower count.
3. Descriptive statistics for loan amount, monthly payment, interest rate, DTI, annual income, existing monthly debt and credit score.
4. Mode for loan status, loan purpose and employment status.
5. Histograms for loan amount, annual income and credit score.
6. Scatter plot and Pearson correlation for annual income vs loan amount.
7. Scatter plot and Pearson correlation for credit score vs interest rate.

## Key calculated results

- Annual income vs loan amount: Pearson correlation approximately **+0.27** (weak positive linear association).
- Credit score vs interest rate: Pearson correlation approximately **-0.76** (strong negative linear association).

These are descriptive, loan-record-level calculations using the 601-row integrated dataset. Borrower-level attributes repeat for borrowers with multiple loans, so the correlation is loan-weighted rather than equally weighted across 500 unique borrowers. Correlation does not establish causation.

## Reproduction

1. Export `SELECT * FROM analytics.vw_loan_borrower_analysis` from SQL Server to `vw_loan_borrower_analysis.csv`.
2. Place the CSV beside the notebook.
3. Install the notebook dependencies in the active Python environment.
4. Run the notebook from top to bottom.

The notebook currently uses a CSV export rather than a live SQLAlchemy / PyODBC connection. Do not document it as a direct database connection.
