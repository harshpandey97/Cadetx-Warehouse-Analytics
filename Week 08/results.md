# Week 08 Results Summary

**Project:** CadetX Heavy Supplier, Inventory & Warehouse Analytics
**Team:** [Team name]
**Data period:** 2019-01-01 to 2024-12-31 (72 months). Holdout: 2024 (12 months). Fitting: 2019 to 2023 (60 months).

## Demand history (confirmed)

**Result:** 30 products and 180 product-branch series, each with 72 months of sales data. Total demand averages 13,153 units a month.
**Seasonality:** weak. Peak-to-trough month ratio is 1.19, lag-12 autocorrelation is 0.16 (below 0.3), so no yearly seasonal model is used.
**Source:** `output/week8_monthly_demand_long.csv`, `output/week8_monthly_demand_wide.csv`

## Forecast accuracy, 2024 holdout (confirmed)

| Method | Pooled WAPE | Series won (of 180) |
|---|---|---|
| Simple exponential smoothing (SES) | 34.6% | 98 |
| Trailing 12-month average | 34.8% | 77 |
| Naive (last month) | 47.1% | 5 |

**Meaning:** SES is the best method overall. The trailing average is almost as good, and naive is clearly worse. Most series chose a low smoothing value (0.1 for 107 series, 0.2 for 65), so forecasts rely on long history more than the latest month.
**Source:** `output/week8_forecast_accuracy_summary.csv`, `output/week8_forecast_accuracy_by_series.csv`

## Total demand, 2024 (confirmed, with a method caveat)

- Actual: 182,814 units
- SES forecast: 185,756 units
- Error: +1.6%

**Caveat:** These are one-step-ahead forecasts. Each month's forecast uses actual data up to the prior month. A real forecast made at the end of 2023 for all of 2024 would be less accurate, so treat 1.6% as the best case, not the expected error.
**Source:** `output/week8_holdout_forecasts.csv`

## Product-branch accuracy (confirmed, not reliable for single orders)

- Median series WAPE (SES): 35.5%
- Error at product-branch level is high, so forecasts are reliable for totals and branch planning, not individual product orders.

## Supplier dependency (D4, D5, confirmed)

- No product has more than 50% of its purchase value from one supplier. The largest single-supplier share for any product is 13.9%.
- High-criticality products make up about 54% of purchase lines (74,793 of 139,077).
- Share of High-criticality purchase spend by supplier ranges from 12.1% to 12.9%. The highest single supplier is Tianjin OEM Supplies at 12.9%, well below a 25% dependency threshold.
- Concentration is at country level only: all eight suppliers are in China.
**Source:** `output/week8_supplier_dependency_by_product.csv`, `output/week8_supplier_exposure.csv`, `output/week8_critical_supplier_exposure.csv`

## Charts and KPI summary

| Chart | What it shows | File |
|---|---|---|
| Accuracy by method | Pooled WAPE for each method | `output/week8_chart1_accuracy_by_method.png` |
| Actual vs SES forecast | 2024 total demand, monthly | `output/week8_chart2_actual_vs_forecast.png` |
| Error distribution | SES WAPE across 180 series | `output/week8_chart3_error_distribution.png` |

KPI file: `output/week8_kpis.csv`

## Headline findings

1. SES is the best forecasting method (34.6% WAPE), and it beats naive by about 13 points.
2. Total 2024 demand is forecast within 1.6% in a one-step-ahead test, which is usable for planning totals.
3. Supplier dependency is low: no product or critical-spend concentration above 13% from any single supplier.

## Recommended actions

1. Use SES for total and branch-level demand planning. Do not use product-branch forecasts for individual orders without a safety margin.
2. Test a multi-month-ahead forecast (for example, forecasting all of 2024 from December 2023) to measure the realistic error.
3. Keep supplier diversification as is, and review the country-level concentration (all suppliers in China) as a separate risk.

## Data issues

- Week 8 Day 1 first reported 26 products and 152 product-branch pairs. The correct figures are 30 products and 180 pairs, confirmed by the product-ID check. The forecast uses the 180-pair grid.
- The `suppliers.csv` name fallback: an early Day 4 run used placeholder supplier names because the file was not loaded. The results above use the real names.
