# 🏬 End-to-End Data Warehousing & BI Project

A complete retail data-warehousing pipeline: **synthetic data generation (Python) → staging → Snowflake star-schema warehouse → analytical SQL**.

![Python](https://img.shields.io/badge/Python-pandas%20%7C%20Faker%20%7C%20NumPy-3776AB?logo=python&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-Data%20Warehouse-29B5E8?logo=snowflake&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-Analytics-orange)
![Model](https://img.shields.io/badge/Model-Star%20Schema-green)

---

## 📌 Overview

This project simulates a retail business with **100 stores, 1,000 customers, 100 products** and **100,000 historical orders (2014 – 2024)**. Python scripts generate realistic source data, which is loaded through a Snowflake **stage layer** into a dimensional model, then queried to answer business questions on sales, discounts, customers, brands and store performance.

## 🏗️ Architecture

![Pipeline architecture](assets/architecture.png)

```
┌────────────────┐    ┌──────────────┐    ┌───────────────────┐    ┌──────────────────┐
│ Python scripts │ →  │  CSV files   │ →  │ Snowflake stage   │ →  │ Star-schema DW   │ → SQL analytics
│ Faker / pandas │    │ (DataFiles/) │    │ (COPY INTO + CSV  │    │ 5 dims + 1 fact  │
│ NumPy          │    │              │    │  file format)     │    │                  │
└────────────────┘    └──────────────┘    └───────────────────┘    └──────────────────┘
```

## ⭐ Data Model (Star Schema)

![ER Diagram](ERdiagram.SnowflakeSchema/snowflakeschema.png)

| Table | Type | Grain / Contents |
|---|---|---|
| `FactOrders` | Fact | One row per order line: quantity, order amount, discount, shipping, total |
| `DimDate` | Dimension | One row per day, 2014-01-01 → 2024-12-31 (day of week, month, quarter, year, weekend flag) |
| `DimCustomer` | Dimension | Customer demographics, address, loyalty program link |
| `DimProduct` | Dimension | Product name, category, brand, unit price |
| `DimStore` | Dimension | Store type, location, region, opening date, manager |
| `DimLoyaltyProgram` | Dimension | Program name, tier (Bronze → Platinum), points accrued |

`FactOrders` references all four main dimensions via foreign keys; `DimCustomer` references `DimLoyaltyProgram`.

## 📁 Repository Structure

```
.
├── scripts/                          # Python data generators
│   ├── DimDateData.py                # Calendar dimension (2014–2024)
│   ├── DimCustomerData.py            # Fake customers via Faker
│   ├── DimProduct.py                 # Products from Excel lookup lists
│   ├── DimStore.py                   # Stores with generated names
│   ├── Historical_Sales.py           # 100k historical fact rows
│   ├── Burst_Store_data.py           # Daily per-store order files (incremental load sim)
│   └── project.py                    # Export tables from a database to CSV
├── DataFiles/                        # Generated dimension CSVs + lookup workbook
├── factorders.csv                    # Generated historical fact data (100,000 rows)
├── Snowflake SQL Queries/
│   ├── creating table & importing data from stage layer/code1.sql
│   ├── querying data from stage layer/code3.sql
│   └── Data analysis queries/code2.sql
├── ERdiagram.SnowflakeSchema/        # Star-schema ER diagram
├── PowerBI_Report_Photos/            # Power BI report screenshots
├── assets/                           # README images (architecture, charts)
└── EndToEndDWBI project.pdf          # Project presentation
```

## 🔄 Pipeline Walkthrough

1. **Generate data** – run the scripts in `scripts/` (each prompts for row count / output filename where relevant).
   - `Historical_Sales.py` derives `DiscountAmount` (2–15 %), `Shipping Cost` (5–15 %) and `TotalAmount = OrderAmount − (Discount + Shipping)`.
   - `Burst_Store_data.py` writes one file per store (`Store_<n>_<DateID>.csv`) to simulate daily incremental feeds.
2. **Stage** – upload the CSVs to a Snowflake internal stage (`util_db.public.my_stage2`).
3. **Create warehouse tables** – run `code1.sql` (DDL with auto-increment keys and foreign keys).
4. **Load** – `COPY INTO` each table using the `CSV_SOURCE_FILE_FORMAT` file format (header skipped, quoted fields, `YYYY-MM-DD` dates).
5. **Explore staged files** – `code3.sql` queries raw staged CSVs directly with `$1, $2…` column references.
6. **Analyse** – `code2.sql` contains the business queries below.

## 📊 Business Questions Answered

- Newest store by opening date (window function `ROW_NUMBER`)
- Customers who ordered from **more than 3 categories** in the last 6 months
- **Monthly sales** for 2024
- **Highest discounts** given in the last year
- Customer with the **maximum lifetime discount** and the one with the **most orders**
- **Top 3 brands** by last year's sales; **top 5 products** by quantity over 3 years
- Customer counts per **loyalty tier**
- **Revenue per store** (manager) for June 2024

## 📈 Power BI Report

An interactive **Orders Overview** report sits on top of the warehouse: KPI cards (≈5M order amount, 465K discounts, 10K orders, 100 customers, 550 avg. order value), a category treemap with field-parameter switching, an age-group funnel, a monthly trend, and brand/year slicers.

| Page 1 – Orders Overview | Page 2 – Age & Monthly Trends |
|---|---|
| ![Page 1](PowerBI_Report_Photos/Page1.png) | ![Page 2](PowerBI_Report_Photos/Page2.png) |

## 🔍 Data Insights

Computed from the generated data (orders that join to a product, 2014 – Jul 2024; 2024 is a partial year):

![Sales insights](assets/sales_insights.png)

## 🚀 Getting Started

```bash
pip install pandas numpy faker openpyxl sqlalchemy pymysql

# generate the calendar and fact data
python scripts/DimDateData.py
python scripts/Historical_Sales.py
```

> The scripts currently contain absolute Windows paths (e.g. to `Store Name Data.xlsx`); adjust them to your local setup. Then execute the SQL files in the order listed above in a Snowflake worksheet.

## 🛠️ Tech Stack

**Python** (pandas, NumPy, Faker, SQLAlchemy) · **Snowflake** (stages, `COPY INTO`, window functions) · **Dimensional modelling** (star schema) · **CSV/Excel** as source formats

## 👩‍💻 Author

**Alisha Tripathi** — [@alisha3693](https://github.com/alisha3693)
