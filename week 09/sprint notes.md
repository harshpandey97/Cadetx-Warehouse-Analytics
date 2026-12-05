# Week 09 Sprint Notes

**Project:** CadetX Heavy Supplier, Inventory & Warehouse Analytics
**Scrum Master:** Harsh Pandey
**Team:** data masters
**Sprint goal:** Set safety stock and reorder points from demand, test them against 2024 demand, and check how well a full-year forecast holds.

## Planning

- Sprint planning meeting held on [date].
- Tasks: F4 and F3 (safety stock, reorder points), F2 (stockout risk), F6 (full-year forecast test), charts and KPI summary.

## Tasks completed

| Task | Description | Status |
|---|---|---|
| F4 and F3 | Safety stock and reorder points | Done (Day 2). Confirmed. |
| Planning check | Product vs branch planning levels | Done (Day 1 and 2). Not reconciled. |
| F2 | Stockout risk against 2024 demand | Done (Day 3). Confirmed, demand-based. |
| F6 | Full-year-ahead forecast test | Done (Day 4). Confirmed. |
| Charts and KPI summary | Lead time, monthly error, safety stock | Done (Day 5). |

## Work done this week

- **Day 1:** Checked planning inputs. Product and branch planning levels do not match (0% agreement).
- **Day 2:** Safety stock (median 38 units) and reorder points (median 83 to 84 units, about one month of demand) for all 180 pairs.
- **Day 3:** Stockout test. Overall 2.0%, rising with lead time to 9.0% at 31 to 45 days. Three series above 15%.
- **Day 4:** Full-year forecast. Total error +2.7%. 72 of 180 series miss by more than 15%, split 32 under and 40 over.
- **Day 5:** Three charts and KPI file.

## Key numbers

- Stockout rate, 2024: 2.0% (target 5%)
- Stockout rate, lead time 31 to 45 days: 9.0%
- Full-year total forecast error: +2.7%
- Series missing by more than 15%: 72 of 180
- Median safety stock: 38 units; median reorder point: 83 to 84 units

## Assumptions

- 95% service level (z = 1.65), 30.4 days per month.
- Planning window is 2024.
- Lead times from `products.csv`.

## Blockers and data issues

- **Planning levels do not reconcile** between `products.csv` and `inventory_master.csv`. Raise with CadetX.
- **Stock-based stockout test is provisional** until the stock unit is confirmed.
- **Monthly drift:** total error ranges from -5.7% to +13.2%, so reorder levels need monthly recalculation.

## Peer contributions

- [Name]: [what they did]
- [Name]: [what they did]
- [Name]: [what they did]

## Next week (Week 10)

- Power BI KPI dashboard using the KPI files from Weeks 4 to 9.

## Submission

- Repo link pasted into the CadetX portal: [date and status]
- Files committed: `week-09/` (output, README, results) and this file.
