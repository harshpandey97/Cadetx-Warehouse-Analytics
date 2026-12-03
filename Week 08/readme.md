# Week 08: Demand Forecasting and Supplier Risk

**Project:** CadetX Heavy Supplier, Inventory & Warehouse Analytics
**Team:** [Name 1 (Data Analyst)], [Name 2 (Data Analyst)], [Name 3 (Data Scientist)]
**Scrum Master this week:** [Name]
**Sprint goal:** Forecast monthly demand per product and branch, test the forecast on 2024, and assess supplier dependency.

## Scope

- F1: Demand forecasting (baseline, trailing average, and simple exponential smoothing)
- D4: Supplier dependency (product level)
- D5: Critical suppliers (High-criticality spend)

## Data

- `stock_ledger.csv`: OUT movements (sales) for demand, 2019-01-03 to 2024-12-31
- `products.csv`: 30 products and criticality levels
- `purchase_orders_header.csv` and `purchase_orders_lines.csv`: received purchase orders for supplier dependency
- `suppliers.csv`: supplier names and IDs

Demand uses OUT (sales) quantities, which reconcile with sales orders. The stock unit question from Weeks 4 to 6 does not affect forecasting.

## Repository structure

```
week-08/
├── README.md
├── results.md
└── output/
    ├── week8_monthly_demand_long.csv
    ├── week8_monthly_demand_wide.csv
    ├── week8_holdout_forecasts.csv
    ├── week8_forecast_accuracy_by_series.csv
    ├── week8_forecast_accuracy_summary.csv
    ├── week8_supplier_dependency_by_product.csv
    ├── week8_supplier_exposure.csv
    ├── week8_critical_supplier_exposure.csv
    ├── week8_kpis.csv
    ├── week8_chart1_accuracy_by_method.png
    ├── week8_chart2_actual_vs_forecast.png
    └── week8_chart3_error_distribution.png
```

## How to run

Run in Google Colab, in this order, with CSVs in `/content/`:

1. Day 1: check demand history (sales period, series length)
2. Day 2: build the monthly demand grid (180 series × 72 months), seasonality, and product check
3. Day 3: forecast and accuracy test on the 2024 holdout
4. Day 4: supplier dependency (D4) and critical-supplier share (D5)
5. Day 5: charts and KPI summary

Day 3 reads the Day 2 output, and Day 5 reads the Day 3 and Day 4 outputs.

## Method

**Demand grid:** monthly OUT quantity per product and branch, with zeros for months without sales, 2019 to 2024.

**Holdout:** the last 12 months (2024). Models are fitted on the first 60 months (2019 to 2023).

**Methods, all one-step-ahead:**
- Naive: next month equals the last actual month.
- Trailing average: mean of the previous 12 months.
- Simple exponential smoothing (SES): smoothing value (alpha, 0.1 to 0.9) chosen per series by the lowest error on the training period only.

**Accuracy:** WAPE = sum of absolute errors ÷ sum of actuals. Pooled WAPE is computed across all series together.

**Supplier dependency (D4):** for each product, the share of received purchase value from its main supplier. A product is flagged if one supplier holds 50% or more.

**Critical suppliers (D5):** share of High-criticality purchase spend by supplier. Dependency threshold: 25%.

## Key results

| Result | Value | Status |
|---|---|---|
| Products and series | 30 and 180 | Confirmed |
| Seasonality (peak to trough) | 1.19, weak | Confirmed |
| Best method (pooled WAPE) | SES, 34.6% | Confirmed |
| Trailing average WAPE | 34.8% | Confirmed |
| Naive WAPE | 47.1% | Confirmed |
| 2024 total forecast error | +1.6% | Confirmed, best case (see Limitations) |
| Median series WAPE (SES) | 35.5% | Confirmed |
| Largest single-supplier share, any product | 13.9% | Confirmed |
| Highest supplier share of High-criticality spend | 12.9% | Confirmed |

Full tables are in `results.md`.

## Headline findings

1. SES is the best method (34.6% WAPE) and beats naive by about 13 points.
2. Total 2024 demand is forecast within 1.6% in a one-step test, which is usable for planning totals.
3. Supplier dependency is low at product and critical-spend level.

## Recommended actions

1. Use SES for total and branch-level demand planning.
2. Test a full-year-ahead forecast to measure realistic error before relying on the 1.6% result.
3. Treat country-level concentration (all suppliers in China) as a separate risk to review.

## Assumptions

- Demand equals OUT (sales) quantity.
- Months with no sales count as zero.
- Holdout is 2024, with 2019 to 2023 used for fitting.
- Supplier dependency uses received purchase value only.

## Limitations

- **One-step-ahead accuracy:** each forecast uses actual data up to the previous month. This overstates accuracy compared with a real forecast made at the start of 2024.
- **Product-branch accuracy:** about 35% WAPE, which is too high for individual order decisions.
- **Supplier names:** an early run used placeholder names because `suppliers.csv` was not loaded. Results use the real names.
- **Reliability score and fill rate** remain outside this week's scope (see Week 7).

## Next week (Week 9)

- Stockout risk (F2), reorder point (F3), safety stock (F4), and scenario forecasts (F6).
- A full-year-ahead forecast test to replace the one-step result.
