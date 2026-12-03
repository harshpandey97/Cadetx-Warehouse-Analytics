<div align="center">

<img src="assets/banner.svg" alt="CadetX Warehouse Analytics banner" width="900"/>
<br/>


![Last commit](https://img.shields.io/github/last-commit/HARSHPANDEY9756/cadetx-warehouse-analytics?style=for-the-badge&color=0969da)
![Stars](https://img.shields.io/github/stars/HARSHPANDEY9756/cadetx-warehouse-analytics?style=for-the-badge&color=8250df)
![Top language](https://img.shields.io/github/languages/top/HARSHPANDEY9756/cadetx-warehouse-analytics?style=for-the-badge&color=2da44e)
![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-T--SQL-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboards-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)

</div>

---

## Contents

Click a section to jump to it. Each week is collapsible.

- [About the project](#about-the-project) · [Dataset](#dataset-at-a-glance) · [Data model](#data-model)
- [Roadmap](#roadmap)
- [Week 1](#week-1) · [Week 2](#week-2) · [Week 3](#week-3) · [Week 4](#week-4) · [Week 5](#week-5)
- [Week 6](#week-6) · [Week 7](#week-7) · [Week 8](#week-8)
- [KPIs](#key-kpis) · [Quick start](#quick-start) · [Repository](#repository-structure)

## About the project

A 12-week applied data project on heavy-equipment supply-chain data. The goal is to **reduce dead stock, prevent stockouts, and improve supplier reliability** across six warehouses.

The project covers supplier performance, inventory optimisation, warehouse operations, and demand forecasting.

## Dataset at a glance

<div align="center">
<img src="assets/dataset_size.svg" alt="Dataset size bar chart" width="760"/>
</div>

| Item | Value |
|---|---|
| Time period | 2019 – 2024 |
| Customers | 500 |
| Suppliers | 8 (all in China) |
| Products (SKUs) | 30 |
| Warehouses (branches) | 6 |
| Purchase orders | 24,000 (21,630 received, 2,370 cancelled) |
| Sales orders | 19,999 (18,033 delivered, 1,967 cancelled) |

<div align="center">
<img src="assets/po_status.svg" alt="Purchase orders received vs cancelled" width="760"/>
</div>

> **Data note:** 2,370 purchase orders (9.9%) have no received date because they are **cancelled**. They are left blank, not filled in. The validation checks are recorded in `week-01/docs/validation_log.csv` and `week-02/docs/validation_checks.csv`.

<div align="center">
<img src="assets/movement_mix.svg" alt="Stock movement mix" width="760"/>
</div>

## Data model

```mermaid
erDiagram
    CUSTOMERS ||--o{ SALES_ORDERS_HEADER : places
    SALES_ORDERS_HEADER ||--|{ SALES_ORDERS_LINES : contains
    PRODUCTS ||--o{ SALES_ORDERS_LINES : sold_as
    SALES_ORDERS_HEADER ||--o| INVOICES : billed_by
    INVOICES ||--o{ PAYMENTS : settled_by
    SUPPLIERS ||--o{ PURCHASE_ORDERS_HEADER : receives
    PURCHASE_ORDERS_HEADER ||--|{ PURCHASE_ORDERS_LINES : contains
    PRODUCTS ||--o{ PURCHASE_ORDERS_LINES : bought_as
    BRANCHES ||--o{ INVENTORY_MASTER : stocks
    PRODUCTS ||--o{ INVENTORY_MASTER : tracked_in
    BRANCHES ||--o{ STOCK_LEDGER : records
    PRODUCTS ||--o{ STOCK_LEDGER : moves
```

## Roadmap

<div align="center">
<img src="assets/roadmap_progress_animated.svg" alt="Animated roadmap progress: 7 of 12 weeks complete" width="760"/>
</div>

- [x] Week 1 — Dataset exploration and exploratory data analysis (submitted)
- [x] Week 2 — Data cleaning and missing-value treatment (complete; 25 of 25 validation checks pass)
- [x] Week 3 — SQL database design and data validation (built; SQL Server run pending)
- [x] Week 4 — Product performance and stock health (complete; overstock result pending verification)
- [x] Week 5 — Inventory turnover, stock aging, and branch analysis (complete; aging is approximate)
- [x] Week 6 — Warehouse throughput, space utilisation, and overstock flags (complete; stock-based results provisional)
- [x] Week 7 — Supplier and customer analytics (complete; received dates match expected dates for 80.4% of POs)
- [x] Week 8 — Demand forecasting and supplier risk (complete; forecasts are one-step-ahead)
- [ ] Week 9 — Stockout risk, reorder points, and safety stock *(on hold: stock unit to be confirmed)*
- [ ] Week 10 — KPI dashboard development in Power BI
- [ ] Week 11 — Model evaluation and business recommendations
- [ ] Week 12 — Final report, documentation, and deployment

<a id="week-1"></a>
<details open>
<summary><h2 style="display:inline">Week 1: Dataset exploration</h2></summary>


### Team
| Name | Role | Ownership (from Week 2 onward) |
|---|---|---|
| Harsh Pandey | Analyst / Scrum Master (Week 1) | Inventory and warehouse |
| Harsh Pandey | Analyst | Supplier and customer |
| Harsh Pandey | Data scientist | Forecasting and risk models |

### Week 1 delivered
- Profiling of all 12 source tables (row counts, nulls, duplicates, primary keys)
- Relationship checks: 16 joins, orphan keys counted
- Cleaning and validation log
- Inventory reconciliation: opening stock + IN − OUT vs current stock
- KPI definitions (10) and analysis questions (10) in `week-01/week-01-eda.ipynb`, section 9
- Draft data dictionary for the 12 source tables

### Key findings (from the real data run)
- 2,370 of 24,000 purchase orders (9.9%) are cancelled, with no received date.
- 393 invoice rows share 197 invoice IDs, so their payments cannot be matched to a single invoice. 403 payment rows also share payment IDs. Both are excluded from payment measures and listed in the validation log.
- Stock reconciles within 1% for all 180 product-branch pairs, but only 1 matches exactly (median gap 66 units). Current stock is 88,853 to 121,013 units per pair while the largest ledger movement is 300, so the unit of measure needs confirming with CadetX.

### Open items
- Data dictionary descriptions (fill from *Fields Documentation.docx*)
- Confirm business rules: excluded order statuses, payment-to-invoice link
- Decide action on each flagged check in the validation log

### Week 1 outputs

| File | What it contains |
|---|---|
| `docs/table_summary.csv` | Row counts, duplicates, nulls and primary-key checks for all 12 tables |
| `docs/relationship_checks.csv` | 16 join checks with orphan-key counts |
| `docs/validation_log.csv` | Data-quality checks with rows failed and the proposed action |
| `docs/cleaning_log.csv` | Every cleaning change, with rows affected |
| `docs/data_dictionary.csv` | Column-level dictionary for the 12 source tables |

</details>

<a id="week-2"></a>
<details open>
<summary><h2 style="display:inline">Week 2: Cleaning and integration</h2></summary>


### Summary
Week 2 cleans the 12 source tables, handles the one column with missing values, checks the cleaned data, and builds one analytical dataset with one row per product and branch (180 rows, 18 columns).

### Missing values
The only column with blanks is `purchase_orders.received_date`: 2,370 blank cells, all for cancelled purchase orders. The blanks are kept, not filled in, and cancelled orders are excluded from delivery and lead-time measures.

### Cleaning rules applied in code
- Extra spaces removed from text; dates converted to real dates (no failures).
- Branch capacity text such as `45230 sqft` converted to a number, with the unit kept in its own column (6 of 6 converted).
- Invoice IDs and payment IDs shared by more than one record are flagged and kept (393 and 403 rows).
- ADJUSTMENT stock movements (2,454 rows) have no direction in the source, so they are excluded from stock checks.

### Validation
25 of 25 checks pass: no rows lost, unique product, branch, order and customer IDs, no missing links between tables, and sales order totals match their lines.

### Analytical dataset
One row per product and branch (180 rows). Main measures:
- **Average monthly units** over the last 12 months (KPI orders only; Cancelled and Returned are excluded).
- **Days of stock**: current stock divided by daily demand over the last 90 days.
- **Actual lead time**: median 17.9 days from order to receipt, against a quoted median of 18 days.

### Open flag: stock quantities
Current stock is about 1,173 months of average demand (median days of stock 52,625). Demand is consistent: ledger OUT movements match KPI sales within 2%. The problem is the stock side, so days of stock, stock value, reorder flags and stockout flags are **not reliable** until CadetX confirms the unit.

### Week 2 outputs

| File | What it contains |
|---|---|
| `week-02-cleaning.ipynb` | Simplified notebook: 9 steps, 25 checks |
| `data-cleaned/analytical_dataset.csv` | 180-row analytical dataset, 18 columns |
| `docs/cleaning_log.csv` | Every cleaning change, with rows affected |
| `docs/validation_checks.csv` | The 25 validation checks and their results |
| `docs/open_flags.csv` | Known problems that block some measures |
| `docs/analytical_dataset_dictionary.csv` | Definition and status for each of the 18 columns (draft) |

</details>

<a id="week-3"></a>
<details open>
<summary><h2 style="display:inline">Week 3: SQL database design and validation</h2></summary>


- Database schema for SQL Server: 12 tables with primary keys, foreign keys and checks (`week-03/sql/01_schema.sql`).
- Keys reflect the Week 1 findings: invoices are keyed on (invoice_id, so_id) and payments on (payment_id, invoice_id), because the single IDs are shared.
- Loader that loads the CSVs in dependency order and checks row counts (`week-03/python/load_to_sql.py`).
- 13 validation queries, each returning PASS or FLAG (`week-03/sql/02_validation.sql`). Results match the Week 1 and Week 2 numbers.
- Tested on SQLite; SQL Server run pending.

</details>

<a id="week-4"></a>
<details open>
<summary><h2 style="display:inline">Week 4: Product performance and stock health</h2></summary>


### Summary
Week 4 measures how revenue, sales volume, and stock are spread across the 30 products, then classifies each product by how fast it moves and how much stock it holds.

### Results
- **Sales period:** 1 January 2019 to 31 December 2024 (2,192 days).
- **Products with sales:** 30 of 30.
- **Revenue:** 25,447,392,560, at a gross margin of 21.6%.
- **Concentration:** 10 products (33% of the range) generate 80% of revenue.
- **Dead stock:** none. Every product sold during the period.
- **Overstock:** all 30 products are flagged at more than 90 days of cover. **This result is pending verification** (see below).

### Open flag: overstock
The stock total is consistent with the ledger (see Week 5), but every product showing 30,000+ days of cover is not yet confirmed as a real business finding. It needs checking against sales volume before it is reported.

### Week 4 outputs

| File | What it contains |
|---|---|
| `week-04/week04_analysis.py` | Day 1: load, profile, check joins |
| `week-04/week04_day2.py` | Day 2: product performance (B1) |
| `week-04/week04_day3.py` | Day 3: fast and slow movers, dead stock (B2, B3) |
| `week-04/week04_day4.py` | Day 4: turnover and stock health (B4, B5) |
| `week-04/week04_day5.py` | Day 5: charts and KPI summary |
| `week-04/results.md` | Results summary for each analysis |
| `week-04/README.md` | Method, results, and limitations |

</details>

<a id="week-5"></a>
<details open>
<summary><h2 style="display:inline">Week 5: Inventory turnover, stock aging, and branch analysis</h2></summary>


### Summary
Week 5 replaces the Week 4 snapshot turnover with a month-end average, measures how old the stock on hand is, and compares turnover across branches and categories.

### Results
- **Turnover (average basis):** 0.14x, equal to 15,454 days of inventory. This replaces the Week 4 snapshot figure of 0.07x.
- **Branch turnover:** ranges from 0.11x at HYD001 to 0.17x at KOL001 and CHN001. Each branch holds about 22 to 24 billion in average stock, but sales differ widely.
- **Category turnover:** all 15 categories fall between 0.13x and 0.15x.
- **Stock age (approximate):** 81% of stock value on hand is over 365 days old.

<div align="center">
<img src="assets/branch_turnover_animated.svg" alt="Animated bars: turnover by branch" width="760"/>
<br/>
<img src="assets/inventory_aging_animated.svg" alt="Animated bars: stock value by age bucket" width="760"/>
</div>

### Data checks
- The stock ledger reconciles with current stock: total difference of 1,526 units (0.008%), with 166 of 180 product-branch pairs matching exactly.
- About 20% of IN and OUT ledger rows (around 55,000) do not match their recorded quantity against the balance change. These are spread evenly across 2019 to 2024, and about 11,300 cannot be explained by same-day ordering.
- The ledger runs to 28 January 2025, past the 2024-12-31 sales period. The turnover calculation uses the sales period only.

### Open flag: aging accuracy
Because of the ledger inconsistencies above, the aging percentages are estimates. The direction (most stock is old) is reliable. The exact shares should not be used for write-down decisions until the ledger ordering is confirmed with the data owner.

### Week 5 outputs

| File | What it contains |
|---|---|
| `week-05/README.md` | Method, results, limitations, and next steps |
| `week-05/results.md` | Results summary for each analysis |
| `week-05/output/week5_turnover_by_product_corrected.csv` | Turnover and days of inventory per product |
| `week-05/output/week5_turnover_by_branch.csv` | Turnover per branch |
| `week-05/output/week5_turnover_by_category_corrected.csv` | Turnover per category |
| `week-05/output/week5_aging_buckets.csv` | Stock value by age bucket |
| `week-05/output/week5_aging_by_product.csv` | Average and oldest lot age per product |
| `week-05/output/week5_kpis.csv` | KPI summary |

</details>

<a id="week-6"></a>
<details open>
<summary><h2 style="display:inline">Week 6: Warehouse throughput, space utilisation, and overstock flags</h2></summary>


### Summary
Week 6 measures how much each branch sells, how floor space compares with stock, and flags overstock and understock. Throughput is confirmed. Stock-based results depend on the stock unit, which CadetX has not yet confirmed, so they are marked provisional.

### Results
- **Throughput (confirmed):** the six branches sell 15,578 units a month on average, 1,121,633 units over 72 months.
  - Highest: CHN001 at 3,211 a month. Lowest: HYD001 at 2,130 a month.
  - Out-to-in ratio: 5.5%.
- **Space vs stock (confirmed, unit-free):** floor space share ranges from 13.2% to 20.0%, while stock share ranges only from 16.2% to 17.0%. KOL001 holds more stock than its space share; DEL001 holds the most space relative to its stock.
- **Stock vs designed maximum (provisional):** current stock is about 333 times `max_stock`.
- **Overstock and understock (provisional):** all 180 product-branch pairs are flagged overstock, with none understock. Median days of cover is 38,170.

<div align="center">
<img src="assets/throughput_animated.svg" alt="Animated bars: throughput by branch" width="760"/>
</div>

### Open flag: stock unit
Total receipts (IN) are about 20.2 million units against 1.1 million sold, and about 95% of received units are still on hand. The stock side is internally consistent with the ledger, so the likely cause is the unit of receipts or a duplication issue. Stock-based results stay provisional until CadetX confirms the unit.

### Week 6 outputs

| File | What it contains |
|---|---|
| `week-06/README.md` | Method, results, and limitations |
| `week-06/results.md` | Results summary, confirmed and provisional |
| `week-06/output/week6_throughput_by_branch.csv` | Monthly throughput per branch |
| `week-06/output/week6_space_utilisation.csv` | Space share, stock share, and utilisation per branch |
| `week-06/output/week6_overstock_understock_flags.csv` | Stock flags per product and branch (provisional) |
| `week-06/output/week6_kpis.csv` | KPI summary with confirmed and provisional status |

</details>

<a id="week-7"></a>
<details open>
<summary><h2 style="display:inline">Week 7: Supplier and customer analytics</h2></summary>


### Summary
Week 7 measures supplier contribution, reliability, and cost, and summarises customer purchase behaviour. Only received purchase orders and delivered sales orders are used.

### Results
- **Supplier contribution:** the eight suppliers (all in China) each hold between 12.1% and 12.9% of received purchase value (312 billion). No supplier dependency.
- **Supplier on-time rate:** 84.2% to 85.3%, a narrow spread. Timeliness does not separate suppliers.
- **Received on expected date:** 80.4% of received POs, with days late ranging from -3 to +7. Actual lead time equals quoted lead time for every supplier, so the dates look derived from the quoted lead time.
- **Cost per unit:** from 13,671 (Guangzhou) to 14,132 (Hangzhou), a spread of 3.4%. This is the only supplier measure that separates suppliers.
- **Customers:** 18,033 delivered orders, 36.1 per customer on average. The top 50 customers hold 14.3% of value, so there is no concentration risk.
- **Not measurable:** fill rate and defect rate, because the PO lines hold only the ordered quantity.

<div align="center">
<img src="week-07/assets/week7_title.svg" alt="Week 07: Supplier and Customer Analytics" width="900"/>
</div>

### Open flag: supplier reliability score
The reliability score in `suppliers.csv` (3 to 5) does not follow the order data. It should not be used as a finding until procurement explains it.

### Week 7 outputs

| File | What it contains |
|---|---|
| `week-07/README.md` | Method, results, and limitations |
| `week-07/results.md` | Results summary with animated charts |
| `week-07/output/week7_supplier_contribution.csv` | Value, PO, and unit shares per supplier |
| `week-07/output/week7_supplier_reliability.csv` | On-time rate and lead time per supplier |
| `week-07/output/week7_supplier_cost_per_unit.csv` | Cost per unit per supplier |
| `week-07/output/week7_customer_behaviour_delivered.csv` | Orders and value per customer (delivered only) |

</details>

<a id="week-8"></a>
<details open>
<summary><h2 style="display:inline">Week 8: Demand forecasting and supplier risk</h2></summary>


### Summary
Week 8 forecasts monthly demand for each of the 180 product-branch series and tests three simple methods on the 2024 holdout. It also checks supplier dependency for products and critical spend.

### Results
- **Demand:** no strong seasonality (peak-to-trough month ratio 1.19; lag-12 autocorrelation 0.16).
- **Best method:** simple exponential smoothing (SES), at 34.6% pooled WAPE. Trailing 12-month average 34.8%, naive 47.1%.
- **Total 2024 demand:** actual 182,814 units; SES forecast 185,756 units (+1.6%).
- **Product-branch error:** median about 35%, too high for individual order decisions.
- **Supplier dependency:** no product has more than 50% of its purchase value from one supplier. The largest single-supplier share for any product is 13.9%.
- **Critical spend:** High-criticality products are about 54% of purchase lines. The highest supplier share of High-criticality spend is 12.9%.

<div align="center">
<img src="week-08/assets/week8_title.svg" alt="Week 08: Demand Forecasting and Supplier Risk" width="900"/>
</div>

### Caveat on the 1.6% result
The forecasts are one-step-ahead: each month uses actual data up to the prior month. A forecast made at the start of 2024 for the full year would be less accurate, so 1.6% is a best case. Testing a full-year-ahead forecast is planned for Week 9.

### Week 8 outputs

| File | What it contains |
|---|---|
| `week-08/README.md` | Method, results, and limitations |
| `week-08/results.md` | Results summary |
| `week-08/output/week8_monthly_demand_long.csv` | Monthly demand for each series, 2019 to 2024 |
| `week-08/output/week8_forecast_accuracy_summary.csv` | Pooled WAPE per method |
| `week-08/output/week8_forecast_accuracy_by_series.csv` | Accuracy per product-branch series |
| `week-08/output/week8_holdout_forecasts.csv` | 2024 forecasts and actuals for each series |
| `week-08/output/week8_supplier_dependency_by_product.csv` | Main supplier share per product |
| `week-08/output/week8_critical_supplier_exposure.csv` | High-criticality spend share by supplier |
| `week-08/output/week8_kpis.csv` | KPI summary |

</details>

<a id="key-kpis"></a>
## Key KPIs

KPIs are calculated from validated source data. Results marked provisional depend on the stock unit, which CadetX has not yet confirmed.

| Area | KPI | Result | Status |
|---|---|---|---|
| Inventory | Turnover (average basis) | 0.14x | Confirmed |
| Inventory | Stock aging over 365 days | 81% of value | Approximate |
| Warehouse | Throughput | 15,578 units a month | Confirmed |
| Warehouse | Out-to-in ratio | 5.5% | Confirmed |
| Warehouse | Overstock pairs | 180 of 180 | Provisional |
| Supplier | Largest supplier value share | 12.9% | Confirmed |
| Supplier | Received on expected date | 80.4% | Confirmed |
| Supplier | Cost per unit spread | 3.4% | Confirmed |
| Supplier | Fill rate, defect rate | Not measurable | No received quantity or defect data |
| Customer | Orders per customer | 36.1 | Confirmed |
| Customer | Top 50 customers' value share | 14.3% | Confirmed |
| Forecasting | Best method WAPE (SES) | 34.6% | Confirmed |
| Forecasting | 2024 total forecast error | +1.6% | Confirmed, one-step-ahead |

## Models to build

- Demand forecasting: SES and trailing average complete; seasonal and full-year-ahead models planned (Week 9)
- Supplier reliability scoring (blocked: score in source data not supported by order data)
- Inventory segmentation using ABC analysis
- Reorder-point and safety-stock estimation (Week 9)
- Stockout risk prediction (Week 9)
- Dead-stock identification
- Inventory optimisation recommendations

## Quick start

**1. Clone the repository**

```bash
git clone https://github.com/HARSHPANDEY9756/cadetx-warehouse-analytics.git
cd cadetx-warehouse-analytics
```

**2. Create a virtual environment**

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

**3. Install dependencies**

```bash
python -m pip install --upgrade pip
pip install pandas numpy scikit-learn statsmodels matplotlib seaborn jupyter sqlalchemy
```

**4. Explore and clean the dataset**

Put the 12 source CSVs in `data/raw/` first. Then open a notebook:

```bash
jupyter notebook week-01/week-01-eda.ipynb
jupyter notebook week-02/week-02-cleaning.ipynb
```

Outputs are written to `data/cleaned/` and `docs/` inside each week's folder.

**5. Run the SQL database (Week 3)**

Run `week-03/sql/01_schema.sql` in SSMS, then:

```bash
python week-03/python/load_to_sql.py --csv-dir data/raw --url "mssql+pyodbc://localhost/CadetX?driver=ODBC+Driver+18+for+SQL+Server&trusted_connection=yes&TrustServerCertificate=yes"
```

Then run `week-03/sql/02_validation.sql` in SSMS.

**6. Run the Weeks 4 to 8 analysis**

Weeks 4 to 8 were run in Google Colab. Each week's README lists the run order and the inputs it needs. Week 8's forecasting reads the Week 8 demand grid, so run Day 2 before Day 3.

**Prerequisites:** Python 3.8 or later, the project dataset (download from the CadetX portal), and, for Week 3, SQL Server with the ODBC Driver 18.

## Technology stack

| Category | Tools |
|---|---|
| Programming | Python |
| Data analysis | Pandas, NumPy |
| Forecasting | NumPy (exponential smoothing), pandas |
| Machine learning | Scikit-learn, Statsmodels |
| Visualisation | Matplotlib, Seaborn, animated SVG, Power BI |
| Database | SQL Server, T-SQL, SQLAlchemy |
| Development | Jupyter Notebook, Google Colab, GitHub Codespaces |
| Version control | Git, GitHub |

## Repository structure

```
cadetx-warehouse-analytics/
├── assets/                    # SVG charts, banner, and roadmap (used by this README)
├── data/
│   ├── raw/                   # the 12 source CSVs (not committed)
│   └── cleaned/               # generated outputs (not committed)
├── week-01/                   # Week 1: notebook, README, sprint notes, docs
├── week-02/                   # Week 2: notebook, README, sprint notes, docs, data-cleaned
├── week-03/                   # Week 3: SQL schema, validation, loader
│   ├── sql/
│   └── python/
├── week-04/                   # Week 4: product performance and stock health
├── week-05/                   # Week 5: turnover, aging, and branch analysis
├── week-06/                   # Week 6: throughput, space utilisation, overstock flags
├── week-07/                   # Week 7: supplier and customer analytics (with animated assets)
├── week-08/                   # Week 8: demand forecasting and supplier risk
├── sprint-notes/              # Scrum Master sprint notes for each CadetX week
├── .gitignore
└── README.md
```

## Project progress

Progress is tracked in the roadmap above. Add validated charts, model results, and Power BI screenshots as the project develops.

## Author

**Harsh Pandey** — Data Science Analyst

- GitHub: [github.com/harshpandey97](https://github.com/harshpandey97)
- LinkedIn: [linkedin.com/in/harsh-pandey-395a10237](https://www.linkedin.com/in/harsh-pandey-395a10237)
- Email: harshpandey6012@gmail.com

## License

Released under the MIT License. Add a `LICENSE` file to the repository to make this official.
