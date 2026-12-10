# End-to-End Microsoft Fabric & Power BI Sales Analytics

**[View Live Interactive Dashboard (Microsoft Fabric App)](https://app.fabric.microsoft.com/Redirect?action=OpenReport&appId=de688d05-7f96-44a7-b9b8-1f1a9684c6d5&reportObjectId=1c9037a3-9b58-4831-9055-d81cc8923b9d&ctid=56c1d497-700b-49cf-8f8d-3dd6b20d522f&reportPage=e2941829358297a824d2&pbi_source=appShareLink&portalSessionId=6720af6a-b800-4322-98c5-8cf3d761265f)**

An end-to-end Data Engineering and Business Intelligence solution built in **Microsoft Fabric** and **Power BI**. This project ingests raw sales data through a Medallion Architecture (Bronze, Silver, Gold), models it into a Star Schema Data Warehouse, and delivers an interactive, Row-Level Security (RLS)-enabled Sales Analytics report via Direct Lake mode.

---

## Project Overview

This project showcases a complete sales data engineering and reporting workflow built within Microsoft Fabric and Power BI. It covers the full data lifecycle—from ingesting raw CSV records and refining them across curated storage layers to designing an interactive executive dashboard for data-driven reporting.

Built on a Medallion Architecture and a Star Schema dimensional model, the solution enables multi-dimensional analysis of revenue, order volume, and customer performance across geographical regions, product categories, and time intervals.

---

## Live Interactive Dashboard

- **Power BI App Link:** [Open Sales Analytics Report in Microsoft Fabric](https://app.fabric.microsoft.com/Redirect?action=OpenReport&appId=de688d05-7f96-44a7-b9b8-1f1a9684c6d5&reportObjectId=1c9037a3-9b58-4831-9055-d81cc8923b9d&ctid=56c1d497-700b-49cf-8f8d-3dd6b20d522f&reportPage=e2941829358297a824d2&pbi_source=appShareLink&portalSessionId=6720af6a-b800-4322-98c5-8cf3d761265f)
- **Note:** Viewing the live Power BI App requires an active Microsoft Fabric / Power BI organizational account with workspace access.

---

## Tech Stack & Tools

| Area | Technologies & Implementation |
|---|---|
| Cloud Data Platform | Microsoft Fabric (Data Factory Pipelines, OneLake, Lakehouse, Data Warehouse) |
| Data Modeling & Storage | Delta Lake (Bronze, Silver, Gold layers), Star Schema, Direct Lake Semantic Model |
| Business Intelligence | Power BI Desktop & Power BI Service (App Publishing) |
| Querying & Calculations | SQL, DAX (Measures, Time Intelligence, `RANKX` / Dense Ranking) |
| Security & Governance | Static & Dynamic Row-Level Security (RLS) |

---

## Architecture & Data Pipeline Workflow

The solution follows a Medallion Architecture, moving data through ingestion, refinement, and analytical modeling before serving it to Power BI.

```text
Sales CSV Dataset
       |
       v
Data Pipeline
(Data Ingestion)
       |
       v
Bronze Layer — Raw Data
       |
       v
Silver Layer — Cleaned and Transformed Data
       |
       v
Gold Layer — Curated Analytical Data
       |
       v
Fabric Warehouse
(Fact and Dimension Tables)
       |
       v
Power BI Semantic Model
       |
       v
Interactive Sales Analytics Dashboard
```

---

## Key Metrics & DAX Measures

Built core DAX measures to track revenue, order efficiency, and customer performance:

- **Total Revenue (INR & USD):** `SUM(Fact_Sales[Revenue])` and `SUM(Fact_Sales[Revenue_USD])`
- **Total Orders:** `COUNTROWS(Fact_Sales)`
- **Total Customers:** `DISTINCTCOUNT(Dim_Customer[Customer_Name])`
- **Total Quantity Sold:** `SUM(Fact_Sales[Quantity])`
- **Average Order Value (AOV):** `DIVIDE([Total Revenue], [Total Orders], 0)`
- **Average Quantity per Order:** `DIVIDE([Total Quantity Sold], DISTINCTCOUNT(Fact_Sales[Order_ID]), 0)`
- **Customer Rank:** Dense ranking of customers by revenue (`RANKX` with the `DENSE` parameter) to power the Top 10 Customers view.

---

## Dashboard Highlights & Visuals

- **Executive KPI Cards:** Displays Total Revenue (₹ & $), Total Orders, Total Quantity Sold, Average Revenue per Order, and Average Quantity per Order with exact number formatting.
- **Interactive Slicers & Reset Action:** Filter dynamically by **Date, Month, Quarter, and Year**, paired with a custom one-click **Clear All Slicers** reset button.
- **Regional Performance:** Clustered bar charts comparing **Revenue by Region** and **Orders by Region** across North, South, East, and West territories.
- **Product Category Breakdown:** Donut charts analyzing **Orders** and **Quantity Sold** across Office Supplies, Electronics, and Furniture, alongside a **Total Revenue by Category** column chart.
- **Monthly Revenue & Orders Trend:** Combo line-and-column chart tracking monthly revenue trajectory alongside order volume.
- **Top 10 Customers Table:** Ranked table highlighting top revenue-generating customers and their total order counts.

---

## Project Screenshots

### 1. Sales Analytics Power BI Dashboard

![Sales Analytics Dashboard](screenshots/Dashboard.png)

### 2. Fabric Data Ingestion Pipeline (`PL_Ingest_Sales`)

![Fabric Data Pipeline](screenshots/pipeline.png)

### 3. Medallion Lakehouse (Bronze, Silver, Gold Tables)

![Fabric Lakehouse](screenshots/lakehouse.png)

### 4. Fabric Warehouse Star Schema

![Warehouse Star Schema](screenshots/warehouse.png)

---

## Author & Contact

**Arpit Khandelwal**

- GitHub: [arpitkhandelwal28](https://github.com/arpitkhandelwal28)

If you find this project useful, consider giving the repository a ⭐ star!
