# Task 03 — Retail Management KPI Dashboard

## Summary
Created an Excel management dashboard from the supplied simulated retail CSV (525 records, 8 original fields).

## KPI baseline (source-derived)
- Net Sales: $813,950.00
- Gross Profit: $287,454.64
- Gross Margin: 35.32%
- Return Rate: 7.81%

## Dashboard contents
- Four KPI cards
- Month and region dropdown filters
- Monthly Net Sales and Gross Profit trend chart
- Category gross-profit comparison chart
- Regional net-sales comparison chart
- KPI reconciliation and validation worksheets

## Definitions
- Net Sales = quantity × unit_price
- Gross Profit = quantity × (unit_price − unit_cost)
- Gross Margin = Gross Profit ÷ Net Sales
- Return Rate = rows with returned=1 ÷ all rows

## Data quality treatment
The supplied CSV includes 10 blank unit_price values and 12 invalid date strings. Missing unit prices are kept blank (not imputed); invalid dates are retained in original data and flagged in cleaned data. Category labels are trimmed and title-cased. Monthly visualization groups valid dates only.

## Validation
Three scenarios are recorded in the Validation worksheet and `validation/validation-results.csv`. Results are calculated from the supplied source. Cross-task reconciliation against Task 02 should be checked against the exact Task 02 cleaned output, because earlier totals can differ if a different source version or treatment was used.

## Files
- `Retail_Management_KPI_Dashboard.xlsx` — dashboard and worksheets
- `data/retail-sales-raw.csv` — original supplied input
- `data/data-dictionary.csv` — supplied dictionary
- `output/cleaned_retail_sales.csv` — standardized and derived output
- `validation/validation-results.csv` — test scenarios
