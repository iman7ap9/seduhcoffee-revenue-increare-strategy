# Data Analytic Project - Revenue Increase Strategy in FMCG Industry

![Dashboard Preview](power bi dashboard/Dashboard overview.png)

> **Live Dashboard:** [View Interactive Dashboard on Power BI (require sign in)](https://app.powerbi.com/groups/me/reports/15aac824-a1e7-4bf9-a5fa-cf7fd690d8e2?ctid=378ad567-6719-4e38-a292-81b176a43f05&pbi_source=linkShare&noSignUpCheck=1)

## Project Overview & Business Problem
Seduh Coffee, a specialty coffee brand selling directly to customers (D2C), aims to increase revenue by 32% by 2026 without increasing advertising costs proportionally. The analysis concentrates on determining product and category priorities, discount performance, sales patterns, and customer segmentation.

## Executive Scorecard

| Key Metrics | Result | Business Significance |
| :--- | :--- | :--- |
| **Total Orders Analyzed** | **23,971** | Completed orders |
| **Total Revenue** | **Rp6,780,045,400** | 2024-2025 total revenue (discounted) |
| **Total Cost Of Goods Sold** | **Rp3,514,085,500** | total basic cost |
| **Total Profit** | **Rp3,265,959,900** | total gross profit |
| **Margin** | **48,17%** | 2024-2025 profit margin |
| **Average Order Value** | **Rp,282,844** | Average value per order |
| **Total Units Sold** | **59606** | Total units sold accross all categories |
| **Total Customers** | **13373** | Total number of customers who have made a transaction |
| **Discount Used** | **Rp468,708,600** | The discount amount issued |

## Tools & Tech Stack
* **SQL** (CTEs, data filtering, aggregations)
* **Python** (`pandas` for RFM modeling)
* **Excel** (data clenaning, PivotTables, Power Query, regression, validation checks)
* **Power BI** (interactive dashboard)

## Methodology & Analytical Workstreams
### A. Channel, Products & Categories Profitability Analysis
* Analyzing which categories and products are the most profitable, rather than just the best-selling.
* Analyzing which sales channel (`Webstore` / `Tokopedia` / `Shopee` / `TikTok Shop`) is the most valuable after discounts.

### B. Trend Analysis: Period-over-period & YoY comparisons
* Identifying monthly revenue trends throughout 2024-2025. Focusing on revenue spike patterns during Ramadan and Harbolnas.

### C. Discount Performance Analysis
* Analyzing whether discounts actually increase profit, or merely boost volume

### D. Define Clean Buyer Buckets & Customer Segmentation (RFM)
* Determine the percentage of customers who have made only a single purchase, as well as the repeat-purchase rate.
* Identifying which acquisition channels bring in the most valuable customers, and comparing Customer Acquisition Cost against customer value.
* Using RFM analysis, customers are grouped into seven segments. (`Champions` , `Loyal Customers` , `Potential Loyalist` , `Need Attention`, `Need Attention` , `At Risk` , `Can't Lose Them` , `Hibernating`) 

## Repository Structure
```text
├── data cleaning/          # data_bersih_Seduh-Coffee (.xlsx) 
├── notebooks/     # RFM_Seduh_Coffee (.ipynb)
├── data processing/       # EDA Exploratory Data Analysis (.xlsx)
├── data processing/SQL Analysis       # Analysis SQL Seduh Coffee (.sql)
├── power bi dashboard/        # Exported dashboard
└── README.md      # Project documentation
