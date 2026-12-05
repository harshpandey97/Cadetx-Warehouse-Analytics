# Week 09: Safety Stock, Reorder Points, Stockout Risk, and Full-Year Forecast Test

**Project:** CadetX Heavy Supplier, Inventory & Warehouse Analytics
**Team:** Harsh Pandey (Data Analyst), [Name 2 (Data Analyst)], [Name 3 (Data Scientist)]
**Scrum Master this week:** Harsh Pandey
**Sprint goal:** Set safety stock and reorder points from demand, test them against 2024 demand, and check how well a full-year forecast holds.

## Scope

- F4: Safety stock
- F3: Reorder points
- F2: Stockout risk (demand-based, with stock-based flags provisional)
- F6: Full-year-ahead forecast test and drift check

## Data

- `week-08/output/week8_monthly_demand_long.csv`: monthly demand per product and branch, 2019 to 2024
- `products.csv`: lead times and planning levels
- `inventory_master.csv`: branch planning levels
- `suppliers.csv`: lead-time reference

Demand is sales (OUT) quantity, so the planning calculations do not depend on the stock unit.

## Repository structure

```
week-09/
├── README.md
├── results.md
└── output/
    ├── week9_safety_stock_reorder_points.csv
    ├── week9_stockout_rate_by_series.csv
    ├── week9_full_year_forecast_error.csv
    ├── week9_kpis.csv
    ├── week9_chart1_stockout_by_leadtime.png
    ├── week9_chart2_monthly_error.png
    └── week9_chart3_safety_stock.png
```

## How to run

Run in Google Colab, in this order, after Week 8's demand grid is available:

1. Day 1: check planning inputs and the agreement between product and branch levels
2. Day 2: safety stock and reorder points per product-branch (F3, F4)
3. Day 3: stockout test against 2024 demand (F2)
4. Day 4: full-year-ahead forecast test (F6)
5. Day 5: charts and KPI summary

## Method

**Safety stock and reorder point (F3, F4)**
- Demand statistics from the last 12 months (2024), per product and branch.
- Daily mean = monthly mean ÷ 30.4. Daily standard deviation = monthly SD ÷ √30.4.
- Safety stock = z × daily SD × √(lead time). z = 1.65 for a 95% service level.
- Reorder point = daily mean × lead time + safety stock.

**Stockout test (F2)**
- For each month of 2024, lead-time demand = that month's sales × (lead time ÷ 30.4).
- A stockout is counted when lead-time demand exceeds the reorder point.

**Full-year forecast test (F6)**
- Trailing 12-month average from 2019 to 2023, held flat for all of 2024.
- No 2024 actuals are used in the forecast. Error is measured against 2024 actuals.

## Key results

| Result | Value | Status |
|---|---|---|
| Median safety stock | 38 units | Confirmed |
| Median reorder point | 83 to 84 units (1.07 months of demand) | Confirmed |
| Overall stockout rate, 2024 | 2.0% (target 5%) | Confirmed |
| Stockout rate, lead time 31 to 45 days | 9.0% | Confirmed |
| Series above 15% stockout | 3 of 180 | Confirmed |
| Full-year total forecast error | +2.7% | Confirmed |
| Series missing by more than 15% | 72 of 180 | Confirmed |
| Planning-level agreement (products vs branches) | 0% | Not reconciled |
| Stock-based stockout test | Not reliable | Provisional |

Full tables are in `results.md`.

## Headline findings

1. Reorder levels protect well overall (2.0% stockout rate).
2. Stockouts concentrate in products with lead times over 30 days.
3. The annual total is usable, but 40% of series drift by more than 15%, so levels need monthly recalculation.

## Recommended actions

1. Recalculate safety stock and reorder points monthly.
2. Raise the service level for long-lead-time products.
3. Review the watch-list series (P015 at AHM001 and CHN001, and P014 at PUN001).
4. Confirm the authoritative planning levels with CadetX.

## Assumptions

- Service level of 95% (z = 1.65).
- 30.4 days per month.
- Planning window is 2024 (12 months).
- Lead times from `products.csv`.

## Limitations

- **Planning levels don't reconcile** between `products.csv` and `inventory_master.csv`.
- **Stock-based tests** depend on the unconfirmed stock unit.
- **Demand variability** is estimated from 12 months only, so it may not capture a full cycle.
- **Stockout test** is a single-year sample, 12 months across 180 series.

## Next week (Week 10)

- Power BI KPI dashboard (requires the Week 9 and earlier KPI files).
