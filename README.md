# Retail Sales Performance & Customer Demographics Dashboard

An end-to-end business intelligence and data analytics project exploring customer purchasing behaviors, cohort retention, and demographic segments using a 1,000-record retail sales dataset. 

This repository contains the complete analytical workflow including **Python data exploration**, **DAX data modeling**, a **Power BI dashboard architecture**, and a **strategic business report**.

---

## 📊 Project Architecture
```
├── sales_dataset.xlsx          # Raw Transactional Dataset
├── dax_measures.dax            # Power BI DAX Modeling Formulas
├── visual_mapping_table.md     # Visual-by-Visual Field Configuration Map
├── final_project_report.md     # Comprehensive Executive Business Report
└── README.md                   # Project Case Study & Documentation
```

---

## 🎯 Project Overview
The goal of this project is to analyze transactional sales data to discover revenue drivers, analyze cohort retention curves, segment customer loyalty tiers, and translate raw data into actionable insights for marketing and logistics teams.

### Tech Stack
- **Data Cleansing & Profiling:** Python, Pandas, NumPy, Jupyter Notebook
- **Spreadsheet Analysis:** Microsoft Excel
- **Data Modeling & Visualization:** Power BI Desktop
- **Language:** DAX (Data Analysis Expressions) for calculations

---

## 📈 Key KPI Metrics

The dashboard tracks five core business KPIs to evaluate performance:

1.  **Total Sales:** **$139.40 Million** — The cumulative transaction revenue.
2.  **Total Transactions:** **1,000** (992 unique order numbers) — Total purchasing activity volume.
3.  **Average Order Value (AOV):** **$139,399.44** — Average transaction size.
4.  **Quantity Sold:** **5,435 units** — Total physical items distributed.
5.  **Revenue per Customer (LTV):** **$147,201.10** — The average lifetime value of an active customer.

---

## 🧠 Advanced Analytical Methodologies

### 1. Cohort Retention Analysis
We tracked customer retention month-over-month to evaluate brand loyalty.
- **The Core Issue:** Month 1 retention drops below **1.5%** in almost every cohort, indicating that the business functions as a purely transactional store rather than a relationship brand.
- **The Opportunity:** Small spikes in retention after 8-10 months suggest that customers only repurchase for high-interval seasonal events.

### 2. Value-Based Customer Segmentation
Using revenue contribution percentiles, the active customer base (947 unique users) was divided into three tiers:
- **High-Value (Top 20% Spend):** 190 customers contributing **47.60%** ($66.35M) of sales, averaging $349,211 per customer.
- **Medium-Value (Middle 30% Spend):** 284 customers contributing **34.59%** ($48.21M) of sales, averaging $169,769 per customer.
- **Low-Value (Bottom 50% Spend):** 473 customers contributing **17.82%** ($24.83M) of sales, averaging $52,505 per customer.

---

## 🖥️ Power BI Dashboard Structure
The dashboard utilizes a premium **Deep Charcoal & Amber Accent (Dark Mode)** theme, creating a professional, visual hierarchy across 4 specialized pages:

### Page 1: Executive Summary
*At-a-glance performance dashboard for senior executives.*
- **Visuals:** Core KPI Cards, MoM Sales Trend Line Chart, Category Sales Donut Chart, Top Cities Bar Chart.
- **Purpose:** Monitors top-line performance, geographic splits, and categories.

### Page 2: Customer Analytics
*Demographics and loyalty segmentation insights.*
- **Visuals:** Customer Segments Value Matrix, Sales by Age Group Bar Chart, Gender Split Donut Chart, Repeat Customer KPI, VIP Customer Table.
- **Purpose:** Highlights core demographics and generates lists of repeat buyers.

### Page 3: Product Analytics
*Product pricing and volume metrics.*
- **Visuals:** Top Products Bar Chart, Category drill-down matrix, Avg Unit Price vs Quantity Scatter Plot, Category Volume Treemap.
- **Purpose:** Assists in inventory planning and identifying product growth drivers.

### Page 4: Deep Dive Insights
*Retention modeling, AI drivers, and operational strategies.*
- **Visuals:** Monthly Cohort Retention Matrix (with conditional formatting), City-Category waterfall revenue bridge, Key Influencers (ML-driven), Strategic Recommendations Panel.
- **Purpose:** Explores customer lifecycle trends and lists immediate business actions.

---

## 💡 Key Business Findings
1.  **Electronics Dominates:** The category generates **36.43%** of overall sales. Laptops ($25.44M) and Mobiles ($25.34M) are the top two individual products.
2.  **Age Influence:** Adults (36-50) and Seniors (50+) drive **60.25%** ($83.99M) of sales, showing that purchasing power is concentrated in older, higher-income age groups.
3.  **Metropolitan Hubs:** Patna ($19.29M) and Kolkata ($18.88M) are the leading revenue-generating cities, followed closely by Bengaluru ($18.77M).
4.  **Sales Slump:** Sales decline significantly in August ($9.45M) and September ($9.18M), compared to the March peak of $13.06M.
5.  **Data Quality Alert:** Order ID `ORD100050` is duplicated 9 times across different transactions, suggesting a database generation collision that requires a primary key constraint fix in the database.

---

## 🚀 Actionable Recommendations
- **Automate Post-Purchase Retention:** Implement a lifecycle email flow (Day 3 check-in, Day 14 recommendation, Day 30 promo code) to combat the high Month 1 drop-off.
- **VIP Client Retention:** Launch an exclusive VIP tier for the top 20% of customers who contribute 47.6% of sales, offering priority services and shipping.
- **Autumn Promo Campaign:** Run clearance bundles (e.g., Laptops and Books) during the August/September sales slump to capture "Back to School" revenue.
- **Cleanse Order Generation:** Standardize transaction records in the IT pipeline to resolve the `ORD100050` ID duplication.

---

## 🛠️ How to Replicate this Project
1.  Review the [DAX Measures](file:///c:/Users/Nawneet%20Kumar/OneDrive/Desktop/task%203/dax_measures.dax) to set up your Power BI data model.
2.  Follow the [Visual Mapping Table](file:///c:/Users/Nawneet%20Kumar/OneDrive/Desktop/task%203/visual_mapping_table.md) to reconstruct the report pages in Power BI.
3.  Read the detailed [Final Project Report](file:///c:/Users/Nawneet%20Kumar/OneDrive/Desktop/task%203/final_project_report.md) for deep-dive analysis.
