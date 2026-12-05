# Week 09 Results Summary

**Project:** CadetX Heavy Supplier, Inventory & Warehouse Analytics
**Team:** data masters
**Planning window:** demand from January to December 2024 (12 months)
**Service level:** 95% (z = 1.65)

## F4 and F3: Safety stock and reorder points (confirmed)

**Result:** Across 180 product-branch series:
- Median safety stock: 38 units (range 16 to 86)
- Median reorder point: 83 to 84 units, about 1.07 months of demand
- Lead times: 4 to 40 days, median 18

**Meaning:** Reorder points cover about one month of sales. The levels are small relative to current stock, and they are calculated from demand alone, so they don't depend on the stock unit.
**Source:** `output/week9_safety_stock_reorder_points.csv`

## Planning-level check (not reconciled)

- The branch safety stock and reorder levels in `inventory_master.csv` match the product levels in `products.csv` for 0% of pairs.
- Median ratio of source safety stock to the demand-based figure: 0.94. The branch levels look demand-based, but the product levels appear to be on a different basis.
**Action:** CadetX to confirm which planning levels are authoritative.

## F2: Stockout risk, tested against 2024 demand (confirmed)

**Result:** A stockout is counted when demand during the lead time exceeds the reorder point.

| Lead time | Stockout rate |
|---|---|
| 14 days or less | 0.1% |
| 15 to 21 days | 1.9% |
| 22 to 30 days | 3.6% |
| 31 to 45 days | 9.0% |

- **Overall stockout rate:** 2.0%, below the 5% target.
- **Watch list (above 15%):** P015 at AHM001 and CHN001, and P014 at PUN001 (each misses in 2 of 12 months).

**Meaning:** The policy protects well overall. Stockouts concentrate in products with lead times over 30 days, where a 95% level is not enough in practice.
**Source:** `output/week9_stockout_rate_by_series.csv`

## F6: Full-year-ahead forecast test (confirmed)

**Result:** A trailing 12-month average, held flat for all of 2024 with no 2024 actuals used:
- Total 2024 actual: 182,814 units. Forecast: 187,714 units. Error: +2.7%.
- Pooled WAPE: 35.5%.
- Monthly total error ranges from -5.7% to +13.2%.
- 72 of 180 series (40%) miss their full-year demand by more than 15%.
- Bias is balanced: 32 series under-forecast, 40 over-forecast.

**Meaning:** The annual total is usable for budgeting. Individual products drift in both directions, so reorder levels set once a year will not hold for many items.
**Source:** `output/week9_full_year_forecast_error.csv`

## Charts and KPI summary

| Chart | What it shows | File |
|---|---|---|
| Stockout by lead time | Stockout rate by lead-time band | `output/week9_chart1_stockout_by_leadtime.png` |
| Monthly error | Total forecast error by month, 2024 | `output/week9_chart2_monthly_error.png` |
| Safety stock | Distribution across 180 pairs | `output/week9_chart3_safety_stock.png` |

KPI file: `output/week9_kpis.csv`

## Headline findings

1. Reorder levels work overall: 2.0% stockout rate in 2024, against a 5% target.
2. Lead time drives stockouts: 9.0% for lead times of 31 to 45 days, against 0.1% at 14 days or less.
3. Annual total is forecast within 2.7%, but 40% of series miss by more than 15%, so monthly re-planning is needed.

## Recommended actions

1. Recalculate safety stock and reorder points every month from the latest 12 months of demand.
2. Raise the service level for products with lead times over 30 days.
3. Review the three watch-list series.
4. Ask CadetX to confirm which planning levels in `products.csv` and `inventory_master.csv` are authoritative.

## Data issues

- The planning levels in `products.csv` and `inventory_master.csv` do not reconcile (0% agreement).
- Stock-based stockout tests are provisional until the stock unit is confirmed.
- Stockout and forecast results use demand data only, so they are not affected by the stock unit question.
