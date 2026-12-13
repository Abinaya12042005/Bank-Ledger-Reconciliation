# Bank vs Ledger Reconciliation

An end-to-end reconciliation project using Python, Excel and Power BI. It matches a bank statement against a ledger, classifies every mismatch, and reports the results in a 3-page dashboard.

Note: all data is synthetic, generated to mimic a real reconciliation workflow.

## Problem
Bank statements and ledgers rarely agree. Finance and MIS teams have to find which entries are missing, duplicated, mistimed or wrong. This project automates that and shows where the problems are and how old they are.

## Approach
1. Data generation: synthetic bank statement (5,060 rows) and ledger (5,000 rows) with injected errors (timing differences, amount mismatches, duplicates, missing entries, bank charges)
2. Cleaning: standardised dates, text fields and amounts (paise-level integers to avoid float errors)
3. Matching in three passes:
   - Exact: customer, type, date and amount all equal
   - Timing difference: same amount, date within +/- 4 days
   - Amount mismatch: same date, amount difference up to Rs 500
4. Leftovers classified as Only in Bank, Only in Ledger or Duplicate in Ledger
5. Reconciliation statement: bank balance + adjustments = ledger balance
6. Excel report with 6 sheets: Summary, Recon_Statement, Exceptions, Aging, Monthly_Trend, Full_Result
7. Validation against the injected-error answer key
8. Power BI dashboard (3 pages): Reconciliation Summary, Exception Details, Transaction Analysis

## Results
- Exact match: 90.91%
- Reconciled (including timing and amount differences): 95.85%
- Total exceptions: 610, each with an age bucket and a suggested action
- Unexplained difference in the reconciliation statement: 0.00
- Validation: 99.12% row-level, 100% group-level (identical duplicate rows cannot be told apart at row level; financial impact is zero)
- Aging: items older than 365 days are the largest exception bucket

## Dashboard

Page 1: Reconciliation Summary (match status, exceptions by type, aging, monthly trend, reconciliation statement)
![Page 1](page1_reconciliation_summary.png)

Page 2: Exception Details (every exception with its age and suggested action)
![Page 2](page2_exception_details.png)

Page 3: Transaction Analysis (2,448 customers, 5,060 bank transactions, Rs 45.7M; trends by month, city, customer type, age group and investment type; dynamic insight cards in DAX)
![Page 3](page3_transaction_analysis.png)

## Repository contents
- Bank_vs_ledger_reconciliation_model.ipynb: Python notebook (data generation, cleaning, matching, report, validation)
- Bank_Ledger_Reconciliation_Report.xlsx: 6-sheet Excel report
- Bank reconciliation.pbix: Power BI dashboard
- bank_statement.csv, ledger.csv, customers.csv, customers_dim.csv, answer_key.csv: input and reference data
- page1, page2 and page3 PNG files: dashboard screenshots

## Tech stack
Python (pandas, numpy), Excel (xlsxwriter), Power BI (DAX), Google Colab

## How to run
1. Open the notebook in Google Colab
2. Run the cells in order
3. Open the .pbix file in Power BI Desktop (point it to the CSV files if prompted)

## Limitations
- Synthetic data, so results are cleaner than real-world data
- Tolerance rules (4 days, Rs 500) are fixed parameters based on the injected errors and would need tuning on real data
- Aging is calculated against a fixed report date (31-Dec-2024)

## Next steps
- Sensitivity test of the date and amount tolerances
- Suggested write-off action per aging bucket

## Author
Abinayaa J
LinkedIn: linkedin.com/in/abinaya-j-69549227b
