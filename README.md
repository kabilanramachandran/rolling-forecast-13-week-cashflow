# 13-Week Rolling Cash-Flow Forecast

> **SAMPLE / SYNTHETIC PORTFOLIO PROJECT** — built to demonstrate method and
> skills. All data is invented; no real clients, employers or results.

**Author:** Kabilan Ramachandran — FP&A Analyst / Senior Accountant | MSc Business Analysis | CIMA in progress (Management Case Study level) | Dubai/UAE & Sri Lanka finance experience
**Category:** FP&A & Forecasting · **Tools:** Python, pandas

## Problem
Short-term liquidity surprises usually come from looking at monthly profit instead of weekly cash timing.

## What this project does
A direct-method 13-week cash forecast that finds the liquidity trough and sizes the buffer.

## Method
1. Build a direct-method receipts/payments view by period.
2. Cumulate from the opening balance to find the liquidity trough.
3. Stress inflows by -10% to size the buffer needed.

## How to run
```bash
pip install -r requirements.txt
python rolling_forecast_13_week_cashflow.py
```
Outputs are written to `outputs/results.md` and `outputs/summary.csv`.
The committed outputs were produced by actually running this code on the
sample dataset — re-running reproduces them exactly (deterministic data).

## Sample data
`data/sample_data.csv` (13 rows) is fully synthetic and labelled as
such in `data/SAMPLE-DATA-NOTICE.txt`. Amounts are in AED where stated,
reflecting a UAE finance context; entities and counterparties are invented.

## Files
- `rolling_forecast_13_week_cashflow.py` — analysis code (runnable)
- `data/sample_data.csv` — synthetic sample dataset
- `outputs/results.md` — computed headline metrics and interpretation
- `outputs/summary.csv` — full computed detail

## Skills shown
FP&A, Forecasting, Scenario analysis, Management reporting · Python, pandas

## Limitations
Sample data and simplified rules: thresholds, rates and weights are documented
in the code and must be replaced with live policy/ERP data before any real
decision. Tax projects are estimators, not tax advice.

## Sample results (synthetic data, verified by running the code)

- Periods modelled: 13
- Total inflows (AED): 4246526.14
- Total outflows (AED): 3566222.11
- Net cash flow (AED): 680304.03
- Opening balance (AED): 320000
- Closing balance (AED): 1000304.03

Full results: `outputs/results.md`.
