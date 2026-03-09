# Fashion Marketing & Sales Analysis

> **Note:** This repository is intended for **technical readers** — analysts, data practitioners, and marketing leads. If you are looking for a business-focused overview with interactive dashboard, please visit the [Portfolio Page](https://hdangnguyen.github.io/projects/fashion-marketing-sales.html).

![Power BI](https://img.shields.io/badge/Power_BI-Dashboard-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power_Query-ETL-green?style=flat-square)
![DAX](https://img.shields.io/badge/DAX-Measures-blue?style=flat-square)

---

## Table of Contents

- [1. Introduction](#1-introduction)
- [2. Repository Structure](#2-repository-structure)
- [3. Dataset & Data Model](#3-dataset--data-model)
- [4. Data Preparation & Modeling](#4-data-preparation--modeling)
- [5. Dashboard Results](#5-dashboard-results)
- [6. Installation & Usage](#6-installation--usage)

---

## 1. Introduction

### Project Overview

This project builds a **tactical Power BI report** for a fashion retail & e-commerce business running multi-channel marketing campaigns (online and offline). The business needed a unified, data-driven view to connect marketing spend to actual sales revenue and optimize budget performance based on key KPIs.

The report is designed to answer three strategic questions for the Marketing Manager:

1. **Budget Overview:** Where is the marketing budget going, and how is it distributed across campaigns, channels, and SKUs?
2. **Campaign Performance:** Which campaigns are delivering results in terms of CPM, CPC, CTR, and ROAS — and which are underperforming?
3. **Revenue Attribution:** How does marketing spend link to sales revenue? Which SKUs and categories generate the best return on investment?

---

## 2. Repository Structure

This repository is organized as follows:

- **`dataset/`**: Contains the raw Excel data file (`[DAC] Project 3 - Dataset.xlsx`) with the three core source tables.
- **`documents/`**: Additional documentation, design thinking files, and supplementary assets.
- **`visualization/`**: Contains the Power BI file (`.pbix`) and a static PDF export of the dashboard.

---

## 3. Dataset & Data Model

The dataset (`[DAC] Project 3 - Dataset.xlsx`) contains three core tables:

1. **`Order`**: Raw order-level data including Order ID, timestamp, source (organic/admin), product, category, price, quantity, COGS, and order status.
2. **`mkt_camp_cost`**: Campaign-level daily marketing spend with CPM, CPC, CTR, impressions, and click metrics per campaign.
3. **`mkt_camp_by_sku_cost`**: Campaign × SKU-level breakdown of ads spend, allocated orders, impressions, inbox/comment counts, and derived ROAS metrics. Includes a `Sample Description` sheet explaining how each marketing KPI is calculated per SKU per campaign.

### Data Model

The data model is built using a **Star Schema** with `Order` as the central Fact table, linked via one-to-many relationships to campaign spend and SKU dimension tables. This structure enables seamless cross-filtering between revenue, marketing costs, and product categories in a single report view.

![Data Model](documents/Data%20Model.png)

---

## 4. Data Preparation & Modeling

### 4.1 Data Transform with Power Query

Since the dataset came from production exports, key transformations included:

- Standardizing data types and cleaning column names across all three tables for consistent joins.
- Creating a unified **Product dimension table** from the SKU-level catalog to enable proper category grouping.
- Deconstructing the flat `mkt_camp_by_sku_cost` table into a relational structure aligned with the Fact table.
- Generating calculated columns to support **ROAS, ROI, and effective Cost-per-Result** metrics across each campaign-SKU combination.

### 4.2 DAX Measures

Key DAX measures created to power the dashboard KPIs:

- **MER (Marketing Efficiency Ratio):** `Total Revenue / Total Ads Spent`
- **ROAS:** Calculated at SKU-level by dividing attributed ad revenue by allocated spend
- **Organic Revenue Rate:** Percentage of revenue not attributable to paid campaigns
- **Profit (Ads vs. Organic):** Segmented profitability by revenue source after deducting COGS and marketing costs

---

## 5. Dashboard Results

For the full detailed business analysis, key insights, and strategic recommendations, please visit the interactive portfolio case study:

[**👉 View Full Interactive Case Study & Insights on Portfolio**](https://hdangnguyen.github.io/projects/fashion-marketing-sales.html)

### 5.1 Marketing & Sales Overview
![Overview Page](documents/dashboard_1.png)

### 5.2 Campaign Performance
![Campaign Performance](documents/dashboard_2.png)

### 5.3 Product Analysis
![Product Analysis](documents/dashboard_3.png)

---

## 6. Installation & Usage

To view and interact with the `.pbix` file locally:

1. **Clone the repository** or download the ZIP.
2. **Install Power BI Desktop**: Download from the [Microsoft Store](https://apps.microsoft.com/store/detail/power-bi-desktop/9NTXR16HNW1T) or the [official website](https://powerbi.microsoft.com/desktop/).
3. **Open the File**: Double-click the `.pbix` file inside the `visualization/` folder.
4. **Reconnect the Data Source (Crucial Step)**:
   - Upon opening, you may see refresh errors because the data paths point to the original local computer.
   - Go to **Home** tab → **Transform data** → **Data source settings**.
   - Select each data source, click **Change Source...**, and browse to the corresponding file in the `dataset/` folder you downloaded.
   - Click **Close** and then **Close & Apply** in Power Query Editor to reload data successfully.
5. **Interact**: Use slicers and filters to explore budget, campaign, and product performance across the report pages.