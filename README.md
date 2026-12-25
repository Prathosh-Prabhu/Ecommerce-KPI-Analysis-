# E-commerce Sales & Customer KPI Analysis

End-to-end analytics project on **~100k real orders from Olist**, a Brazilian e-commerce marketplace.
Raw CSVs are loaded into **MySQL**, transformed into a **star schema** with SQL, validated automatically,
analyzed with **SQL and Python (statistical tests)**, and reported in a **Power BI dashboard** and an
**Excel what-if model**.

**Tools:** MySQL 8 · SQL (CTEs, window functions) · Python (pandas, SQLAlchemy, SciPy, matplotlib/seaborn) · Jupyter · Power BI (DAX, star-schema model) · Excel (pivot tables, slicers, XLOOKUP)

![Power BI - Executive Overview](images/dashboard_executive_overview.png)

---

## Business questions

1. How are revenue, orders and average order value (AOV) trending, and which categories drive revenue?
2. Do customers come back? How do monthly cohorts retain, and which customer segments should marketing target?
3. Do late deliveries hurt review scores and repeat purchases, and where are deliveries late?
4. Which sellers, payment methods and categories matter most (including shipping cost relative to price)?

## Key findings

Scope: non-canceled orders in complete months, **Jan 2017 - Aug 2018** (97,910 orders, R$ 15.68M revenue, AOV R$ 160.18).

| # | Finding | Evidence |
|---|---|---|
| 1 | **Growth, but almost no loyalty.** Revenue grew ~8x during 2017, yet ~97% of customers bought only once (repeat rate 3.0%) and monthly cohort retention stays below 1%. | SQL Q1, Q4, Q5 · cohort heatmap |
| 2 | **Late delivery destroys satisfaction.** Late orders average **2.3 stars vs 4.3** on time; 54% of late orders get 1 star vs 7% on time. Significant with a large effect (Mann-Whitney U, rank-biserial r = -0.64). | SQL Q7 · notebook test 1 |
| 3 | **A late first order lowers the chance of coming back:** 3.1% vs 4.1% repeat rate (~25% lower; chi-square p = 0.002). Holds when same-day "split checkout" orders are excluded (p = 0.001). | SQL Q9 · notebook test 2 |
| 4 | **Delivery problems are regional.** 6.8% of orders arrive late overall, but Northeast states are 2-5x worse than São Paulo (AL 21.5% vs SP 4.5%). | SQL Q8 · Delivery page |
| 5 | **Revenue is concentrated.** 18 of 74 categories make up 80% of product revenue; "At risk high-value" one-time buyers (14.7% of customers) hold ~27% of revenue. | SQL Q2, Q6 (RFM) |

**Recommendations:** (1) fix delivery estimates and carriers for the Northeast first; (2) prioritize shipping
of new customers' first orders; (3) run a win-back campaign for "At risk high-value" customers.

**Limitations:** these are associations, not proof of cause (e.g. region may affect both lateness and
repeat buying); repeat purchases are rare, so absolute differences are small; data covers 2016-2018 only.

---

## Architecture (ELT)

```
Kaggle CSVs (9 files, 1.55M rows)
      │  pipeline/extract_load.py      Extract + Load: CSV -> raw_* tables (as-is, all text)
      ▼
MySQL  raw_*  ──► sql/02_staging.sql   Transform: types, cleaning, dedup, derived fields  -> stg_*
              ──► sql/03_star_schema.sql  Star schema: 2 fact + 4 dimension tables        -> fact_*, dim_*
              ──► pipeline/validate.py  32 automated data-quality checks (PASS/FAIL)
      │
      ├──► sql/04_analysis.sql          16 business queries (window functions, cohorts, RFM)
      ├──► notebooks/01_analysis.ipynb  Statistical tests + charts (images/)
      ├──► powerbi/                     4-page Power BI dashboard (34 DAX measures)
      └──► pipeline/export_excel.py     Excel workbook: pivots, slicers, what-if model
```

`pipeline/run_pipeline.py` runs load -> staging -> star schema -> validation in one command (~45 s) and stops
if any check fails.

### Star schema

```mermaid
erDiagram
    dim_customer ||--o{ fact_orders : places
    dim_date     ||--o{ fact_orders : on
    dim_customer ||--o{ fact_order_items : buys
    dim_date     ||--o{ fact_order_items : on
    dim_product  ||--o{ fact_order_items : "sold as"
    dim_seller   ||--o{ fact_order_items : sells

    fact_orders {
        varchar order_id PK
        varchar customer_unique_id FK
        date order_date FK
        decimal order_value
        decimal freight_value
        varchar main_payment_type
        int delivery_days
        tinyint is_late
        tinyint review_score
        tinyint is_first_order
    }
    fact_order_items {
        varchar order_id PK
        int order_item_id PK
        varchar product_id FK
        varchar seller_id FK
        varchar customer_unique_id FK
        date order_date FK
        decimal price
        decimal freight_value
    }
    dim_customer {
        varchar customer_unique_id PK
        varchar city
        char state
        date cohort_month
        int total_orders
        tinyint is_repeat_customer
    }
    dim_product {
        varchar product_id PK
        varchar category_name
        int weight_g
        int volume_cm3
    }
    dim_seller {
        varchar seller_id PK
        varchar city
        char state
    }
    dim_date {
        date date_key PK
        smallint year
        tinyint month
        char month_label
        varchar day_name
        tinyint is_weekend
    }
```

Two fact tables at different grains: **`fact_orders`** (one row per order: value, payment, delivery, review)
and **`fact_order_items`** (one row per item sold: product, seller, price). Key columns only are shown above (also saved as [images/er_diagram.png](images/er_diagram.png)).

### Data cleaning highlights (staging)

- Used `customer_unique_id` (one per person) instead of `customer_id` (one per order) - otherwise every customer looks like a first-time buyer.
- Kept the latest review per order (547 orders had several), translated categories to English (2 were missing from the translation table), and labelled 610 products with no category as `unknown`.
- Cleaned messy seller city names, removed 42 geolocation points outside Brazil, and set two 0-installment payments to 1.
- Flagged incomplete edge months (2016, Sep-Oct 2018) with `is_complete_month` so trends aren't distorted.
- Defined KPIs consistently everywhere: *canceled* = canceled or unavailable; *late* = delivered after the estimated date.

### Validation (`pipeline/validate.py`)

32 checks in 6 groups - uniqueness, referential integrity, value ranges, completeness, reconciliation
(e.g. item revenue in the raw CSV data = item revenue in the star schema) and business rules. The pipeline exits with an error if any fail.

---

## Analysis

### SQL (`sql/04_analysis.sql`)
16 queries answering 12 questions: monthly trend with month-over-month growth (`LAG`), category Pareto
(`RANK` + running total), busiest days (Black Friday 2017: 1,166 orders), repeat rate and time to second order,
**cohort retention**, **RFM segmentation** (`NTILE`), late delivery vs reviews, delivery by state, late first
order vs repeat purchase, top sellers (`DENSE_RANK`), payment/installments, and freight-to-price by category.

### Python (`notebooks/01_analysis.ipynb`)
Re-checks the KPIs against SQL, then runs two hypothesis tests:
- **Mann-Whitney U** - late vs on-time review scores (ordinal 1-5 data, so a non-parametric test).
- **Chi-square test of independence** - late first order vs repeat purchase, with a 95% confidence interval and a robustness check.

| Monthly revenue | Late delivery vs review | Cohort retention |
|---|---|---|
| ![](images/monthly_revenue.png) | ![](images/late_vs_review.png) | ![](images/cohort_retention.png) |

| Category Pareto | Late first order vs repeat | RFM segments |
|---|---|---|
| ![](images/category_pareto.png) | ![](images/late_first_order_repeat.png) | ![](images/rfm_segments.png) |

---

## Power BI dashboard (`powerbi/`)

Star-schema model with 6 relationships, a marked date table, **34 DAX measures** (time intelligence,
`RANKX` top-N, `TREATAS`, cohort retention) and 3 calculated columns. All DAX results were checked against SQL.
All measures are documented in [`powerbi/measures.dax`](powerbi/measures.dax).

| Page | What it shows |
|---|---|
| **Executive Overview** | Revenue, orders, AOV, review, repeat rate; revenue/orders by month; top 10 categories; payment mix |
| **Customers** | Cohort retention matrix; first-time vs returning orders; customers by state |
| **Delivery & Satisfaction** | Review score and % 1-star by delivery bucket; % late by state; delivery trend |
| **Sellers & Products** | Top sellers with service metrics; freight % by category; installments vs AOV |

| Customers | Delivery & Satisfaction | Sellers & Products |
|---|---|---|
| ![](images/dashboard_customers.png) | ![](images/dashboard_delivery.png) | ![](images/dashboard_sellers_products.png) |

---

## Excel workbook (`excel/olist_kpi_analysis.xlsx`)

Built by `pipeline/export_excel.py` from two SQL views (`sql/05_excel_extracts.sql`).

- **Pivots** - 3 pivot tables (revenue by category and year; monthly orders, revenue and AOV via a calculated field;
  delivery by state) with **Year** and **Payment type slicers** connected to all three.
- **What-If Model** - pick a category and scenario; **XLOOKUP** pulls its baseline and projects orders, AOV, revenue,
  % late and average review. Includes two **sensitivity tables** (order growth x price change; late-rate cut vs review).
- **Data** is one row per order (97,910 rows), so order-level metrics like review score aren't double-counted.

| Pivot tables + slicers | What-if model |
|---|---|
| ![](images/excel_pivots.png) | ![](images/excel_whatif_model.png) |

---

## How to run it

**Requirements:** MySQL 8.0+, Python 3.10+, Power BI Desktop + [MySQL Connector/NET](https://dev.mysql.com/downloads/connector/net/) (dashboard), Excel 2021 / Microsoft 365 (workbook).

1. **Get the data:** download the [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) and unzip the 9 CSVs into `data/raw/`.
2. **Create the database:** run `sql/01_raw_schema.sql` once in MySQL Workbench as root. It creates the `olist` database, the raw tables and a project login (`olist_user`).
3. **Configure:** copy `.env.example` to `.env` (edit it if your host, port or login differ).
4. **Install packages:** `pip install -r requirements.txt`
5. **Run the pipeline:** `python pipeline/run_pipeline.py` (or open `notebooks/00_run_pipeline.ipynb`). Use `--skip-load` to rebuild only staging + star schema.
6. **Analysis:** run `sql/04_analysis.sql` in Workbench and `notebooks/01_analysis.ipynb` in Jupyter.
7. **Dashboard:** open `powerbi/olist_kpi_dashboard.pbip` in Power BI Desktop and click **Refresh** (server `localhost:3306`, database `olist`, Database credentials from `.env`).
8. **Excel:** `python pipeline/export_excel.py` (Windows with Excel; close the workbook first). `--no-pivots` writes the data and model without pivot tables.

## Repository structure

```
├── data/raw/            Olist CSVs (not in the repo - download from Kaggle)
├── pipeline/
│   ├── extract_load.py  Load CSVs into raw MySQL tables
│   ├── run_pipeline.py  Run load -> staging -> star schema -> validation
│   ├── validate.py      32 data-quality checks
│   └── export_excel.py  Build the Excel workbook
├── sql/
│   ├── 01_raw_schema.sql      Database, login and raw tables (run once)
│   ├── 02_staging.sql         Cleaning and derived fields
│   ├── 03_star_schema.sql     Fact and dimension tables
│   ├── 04_analysis.sql        Business questions
│   └── 05_excel_extracts.sql  Views for the Excel workbook
├── notebooks/
│   ├── 00_run_pipeline.ipynb  Run the pipeline from Jupyter
│   └── 01_analysis.ipynb      Statistical tests and charts
├── powerbi/             Power BI project (.pbip), DAX reference, theme
├── excel/               Excel workbook
├── images/              Charts and dashboard screenshots
├── .env.example         Database connection settings template
└── requirements.txt
```

## Data source

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle),
licensed CC BY-NC-SA 4.0. Orders from 2016-2018; monetary values are in Brazilian reais (R$).

## Author

**Prathosh Selluka** - Computer Science & Financial Economics, UMBC · [GitHub](https://github.com/Prathosh-Prabhu)
