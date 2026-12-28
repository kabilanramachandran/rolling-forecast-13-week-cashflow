# 13-Week Rolling Cash-Flow Forecast

**A direct-method 13-week cash forecast that finds the liquidity trough and sizes the buffer.**

By **Kabilan Ramachandran** — FP&A Analyst / Senior Accountant · MSc Business Analysis · CIMA in progress (Management Case Study level) · 7+ years UAE & Sri Lanka finance
Category: FP&A & Forecasting · Tools: Python, pandas

> **Dashboard first** — the story in one view, detail below.

![13-Week Rolling Cash-Flow Forecast — dashboard summary from sample data](outputs/dashboard.png)
*The dashboard above is computed from this project's synthetic sample data — not real company results.*

![13-Week Rolling Cash-Flow Forecast — chart from sample data](outputs/chart.png)
*Chart computed from this project's synthetic sample data by running the code — not real company results.*

## Headline results (sample data)

| Metric | Sample value |
|---|---:|
| Periods modelled | 13 |
| Total inflows (AED) | 4,246,526 |
| Total outflows (AED) | 3,566,222 |
| Net cash flow (AED) | 680,304 |
| Opening balance (AED) | 320,000 |
| Closing balance (AED) | 1,000,304 |

> **Insight:** Liquidity trough: AED 474,260 in Week 1 — the period to protect with collections or payment timing.

## Why weekly cash, not monthly profit
Profit is an opinion about a period; payroll, rent and supplier runs are facts about a Tuesday. Most liquidity crises in otherwise profitable businesses are timing crises — receivables landing in week 6 while obligations fall due in week 3. A 13-week direct-method forecast exists to make that gap visible while there is still time to act: accelerate a collection, resequence a payment run, or arrange a facility before the bank asks questions.

## How a finance team would use this
Each week the forecast rolls forward: last week's forecast receipts and payments are replaced by actuals, variances are explained in one line each, and a new week 13 is added. The number management watches is not the closing balance — it is the **trough**: the lowest projected balance and the week it lands. In this sample run the trough is AED 474,260 in Week 1 against an opening balance of AED 320,000, and four of the thirteen weeks have negative net flow, which is exactly the pattern that surprises teams who only look at month-end.

## The stress test, in plain terms
The model also asks: what if every week's inflows arrive 10% light? On these sample numbers that removes AED 424,653 from the closing balance before any management action. That single sensitivity number is how you size a buffer or a revolving facility — not by gut feel, but by the cash consequence of a plausible shortfall.

## Adapting it to your business
Live use replaces the sample CSV with three feeds: the receivables ledger (by expected receipt date, not invoice date), the payables/payment-run calendar, and fixed obligations (payroll, rent, debt service, VAT and Corporate Tax payment dates). I typically add receipt-probability weighting by customer behaviour and a covenant/headroom line where facilities exist. The structure, trough logic and stress test stay exactly as shown here.

## The business problem
Short-term liquidity surprises usually come from looking at monthly profit instead of weekly cash timing.

## How it works
1. Build a direct-method receipts/payments view by period.
2. Cumulate from the opening balance to find the liquidity trough.
3. Stress inflows by -10% to size the buffer needed.

## What this shows — hire me for
This project demonstrates rolling forecasts, driver-based budgets and scenario models — and a forecast your board can challenge line by line, not a spreadsheet that only balances. The method transfers directly to live ERP/reporting data; the sample dataset is only there so you can verify the logic yourself.

Want this built on your data? See my services and contact options: **[https://kabilanramachandran.github.io/](https://kabilanramachandran.github.io/)**

## Run it yourself
```bash
pip install -r requirements.txt
python rolling_forecast_13_week_cashflow.py
```
Outputs are written to `outputs/results.md` and `outputs/summary.csv`.
The committed outputs were produced by actually running this code on the
sample dataset — re-running reproduces them exactly (deterministic data).

## Sample data & honesty note
> **Sample / synthetic portfolio project.** `data/sample_data.csv` (13 rows) is invented and labelled in `data/SAMPLE-DATA-NOTICE.txt`; every number above was produced by actually running this code on that dataset. No real clients, employers or results are claimed. Amounts are in AED where stated, reflecting a UAE finance context.

## Files
- `rolling_forecast_13_week_cashflow.py` — analysis code (runnable)
- `data/sample_data.csv` — synthetic sample dataset
- `outputs/results.md` — computed headline metrics and interpretation
- `outputs/summary.csv` — full computed detail
- `outputs/chart.png` — chart rendered from the computed sample outputs

## Skills shown
FP&A, Forecasting, Scenario analysis, Management reporting · Python, pandas

## Limitations
Sample data and simplified rules: thresholds, rates and weights are documented in the code and must be replaced with live policy/ERP data before any real decision. Tax projects are estimators, not tax advice.

---
Related projects: [scenario-planning-revenue-sensitivity](https://github.com/kabilanramachandran/scenario-planning-revenue-sensitivity) · [driver-based-budget-model](https://github.com/kabilanramachandran/driver-based-budget-model)
