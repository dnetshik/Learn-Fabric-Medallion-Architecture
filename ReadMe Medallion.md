# Microsoft Fabric Medallion Architecture – Sales Analytics

## Project Overview

This project demonstrates the implementation of a Medallion Architecture using Microsoft Fabric, PySpark, and Delta Lake.

The solution processes sales data through three layers — Bronze, Silver, and Gold — transforming raw data into structured, analytics-ready datasets.

## Architecture

**Bronze → Silver → Gold**

### 1. Bronze Layer – Raw Data

- Loaded the original sales CSV file into Microsoft Fabric Lakehouse.
- Created the `bronze_sales` Delta table.
- Preserved the source data for downstream processing.

### 2. Silver Layer – Data Cleaning and Transformation

- Removed duplicate Order IDs.
- Handled missing values in critical columns.
- Standardised text fields.
- Converted OrderDate into a date format.
- Filtered invalid quantities, prices, discounts, and sales amounts.
- Created the `silver_sales` Delta table.

### 3. Gold Layer – Business Analytics

Created three aggregated Delta tables:

- `gold_sales_summary` – Overall sales performance, orders, customers, quantities, and revenue.
- `gold_sales_by_product` – Sales performance grouped by product.
- `gold_sales_by_month` – Monthly sales performance.

## Technologies Used

- Microsoft Fabric
- Fabric Lakehouse
- PySpark
- Python
- Delta Lake
- SQL
- GitHub
- Medallion Architecture

## Project Objectives

- Implement an end-to-end data engineering workflow.
- Apply data quality checks and transformation techniques.
- Build a structured data architecture.
- Prepare curated datasets for reporting and business intelligence.
- Practise version control using GitHub.

## Repository Structure

```text
fabric-medallion-architecture/
│
├── README.md
└── medallion_sales.ipynb
```

*Note: Update the notebook filename above if your downloaded notebook has a different name.*

## Project Status

- [x] Bronze layer completed
- [x] Silver layer completed
- [x] Gold layer completed
- [x] Notebook exported and uploaded to GitHub
- [x] Project documentation created
- [ ] Data pipeline orchestration
- [ ] Power BI reporting integration

## Author
Donald Netshikulwe
##
Data Engineering | Microsoft Fabric | PySpark | SQL | Power BI
