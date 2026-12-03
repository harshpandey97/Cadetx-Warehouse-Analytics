# Week 08 Sprint Notes

**Project:** CadetX Heavy Supplier, Inventory & Warehouse Analytics
**Scrum Master:** [Name]
**Team:** [Name 1 (Data Analyst)], [Name 2 (Data Analyst)], [Name 3 (Data Scientist)]
**Sprint goal:** Forecast monthly demand per product and branch, test it on 2024, and assess supplier dependency.

## Planning

- Sprint planning meeting held on [date].
- Tasks: F1 (demand forecasting), D4 and D5 (supplier dependency and critical suppliers), charts and KPI summary.

## Tasks completed

| Task | Description | Status |
|---|---|---|
| Demand history | Sales period and series length check | Done (Day 1). Corrected from 26 to 30 products. |
| Demand grid | 180 series × 72 months, seasonality | Done (Day 2). Weak seasonality. |
| F1 | Forecast and accuracy test on 2024 holdout | Done (Day 3). SES best at 34.6% WAPE. |
| D4 and D5 | Supplier dependency and critical-supplier share | Done (Day 4). No single-supplier dependency. |
| Charts and KPI summary | Accuracy, actual vs forecast, error spread | Done (Day 5). |

## Work done this week

- **Day 1:** Found 26 products and 152 pairs with sales, which was wrong. A product-ID check showed 30 products and 180 pairs, all with sales. Corrected.
- **Day 2:** Built the 180 × 72 monthly grid. Weak seasonality (peak-to-trough 1.19, lag-12 autocorrelation 0.16), so non-seasonal methods were used.
- **Day 3:** Tested naive, trailing 12-month average, and SES. SES had the lowest pooled WAPE (34.6%). 2024 total forecast error +1.6%.
- **Day 4:** Supplier dependency and critical spend. Largest single-supplier share 13.9%; highest share of High-criticality spend 12.9%.
- **Day 5:** Three charts and KPI file saved.

## Key numbers

- Series: 180 (30 products × 6 branches)
- Best method: SES, 34.6% pooled WAPE (trailing average 34.8%, naive 47.1%)
- 2024 actual: 182,814 units; SES forecast: 185,756 units (+1.6%)
- Median series WAPE (SES): 35.5%
- Largest single-supplier share of any product: 13.9%

## Assumptions

- Demand equals OUT (sales) quantity; months with no sales count as zero.
- Holdout is 2024; models fitted on 2019 to 2023.
- Forecasts are one-step-ahead.
- Single-supplier dependency threshold: 50% of product purchase value. Critical-spend threshold: 25%.

## Blockers and data issues

- **One-step-ahead forecast:** the 1.6% total error uses actuals up to the prior month. A real forecast made at the start of 2024 would be less accurate. Test a full-year-ahead forecast in Week 9.
- **Product-branch accuracy:** about 35% WAPE, not reliable for individual orders.
- **Early Day 1 count error:** 26 products reported instead of 30. Corrected.
- **Supplier names:** a fallback file was used in one run. Corrected by re-uploading `suppliers.csv`.

## Peer contributions

- [Name]: [what they did]
- [Name]: [what they did]
- [Name]: [what they did]

## Next week (Week 9)

- Stockout risk (F2), reorder point (F3), safety stock (F4), and scenario forecasts (F6).
- Full-year-ahead forecast test.

## Submission

- Repo link pasted into the CadetX portal: [date and status]
- Files committed: `week-08/` (output, README, results) and this file.
