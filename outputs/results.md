# Results — 13-Week Rolling Cash-Flow Forecast

> SAMPLE / SYNTHETIC DATA — computed by running the code on the
> invented dataset in `data/sample_data.csv`. Not real company results.

## Headline metrics

- **Periods modelled:** 13
- **Total inflows (AED):** 4246526.14
- **Total outflows (AED):** 3566222.11
- **Net cash flow (AED):** 680304.03
- **Opening balance (AED):** 320000
- **Closing balance (AED):** 1000304.03
- **Lowest closing balance (AED):** 474260.23
- **Period of lowest balance:** Week 1
- **Periods with negative net flow:** 4
- **Average period net flow (AED):** 52331.08

## Interpretation

- Liquidity trough: AED 474,260 in Week 1 — the period to protect with collections or payment timing.
- Sensitivity: a 10% inflow shortfall in every period would reduce the closing balance by AED 424,653 before any management action.
- Method: direct-method cash flow (receipts less payments), cumulative closing balance from the stated opening balance.

Full detail: `outputs/summary.csv`.
