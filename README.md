# Sales Trend Analysis for an E-Commerce Business

Analysed **172,838 session records across 27 countries** (Jan 2023 – Dec 2024) using MySQL and Python.
**Italy ($14.1M)** and the **U.S. ($12.6M)** are the top markets by sales (54.3% of $49.2M total).

## Pipeline
raw CSV (174,788 rows) → PostgreSQL staging → SQL cleaning (172,838 clean + 1,950 rejected) → Jupyter analysis → insights

## Folder structure
```
data/raw/ecommerce_sessions_raw.csv      raw, messy export
data/clean/sessions_clean.csv            output of SQL cleaning
data/clean/sessions_rejected.csv         excluded rows with reject_reason
sql/01_create_staging.sql                schema + load raw CSV (text columns)
sql/02_clean_data.sql                    standardise, validate, de-duplicate
sql/03_data_quality_checks.sql           6 PASS/FAIL checks
sql/04_business_queries.sql              KPI, country, trend, channel queries
sql/05_export_clean.sql                  export clean + rejected CSVs
notebooks/ecommerce_sales_trend_analysis.ipynb
scripts/generate_raw_data.py             synthetic data generator (seed 42)
images/  outputs/                        charts and summary CSVs
```

## How to run (from the project root)
```bash
createdb ecom_db
psql -d ecom_db -f sql/01_create_staging.sql
psql -d ecom_db -f sql/02_clean_data.sql
psql -d ecom_db -f sql/03_data_quality_checks.sql
psql -d ecom_db -f sql/05_export_clean.sql
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook notebooks/ecommerce_sales_trend_analysis.ipynb
```
(The `clean` CSVs are already included, so you can open the notebook directly.)

## Data issues fixed in SQL
Duplicate sessions (1,350) · mixed date formats · country aliases (USA/U.S./italia/ITALY) · `$1,234.50` text values ·
case/spacing/underscore variants · Yes/No vs 1/0 flags · missing values · invalid rows (future dates, negative or
missing sales, sales on non-purchase sessions, missing IDs/countries).

## Key findings
- 2024 sales +20.7% vs 2023; Nov–Dec = 22.4% of sales
- Returning customers convert 21.9% vs 13.9% for new
- Mobile = 49% of sessions but converts 14.6% vs 20.4% on desktop
- Discounts cut order value ($1,794 → $1,320) without lifting conversion
