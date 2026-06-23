# Executive Sales Performance & Customer Analytics Report

**Prepared By:** Senior Data Analyst & Power BI Consultant  
**Date:** June 23, 2026  
**Audience:** C-suite Executives & Sales Operations Leaders  

---

## 1. Executive Summary
This report presents a comprehensive, data-driven analysis of a sales dataset comprising 1,000 transactions, multiple cities, and diverse customer demographics. The analysis highlights key revenue drivers, customer behavior profiles, product performance, and retention trends.

**Key Findings:**
- **Top-Line Sales:** The business generated **$139,399,439.65** in total sales across 1,000 transactions, with an Average Order Value (AOV) of **$139,523.63** (excluding data anomaly adjustments).
- **Core Category Driver:** **Electronics** is the dominant category, driving **36.43%** ($50.78M) of total sales. Individual products such as Laptops ($25.44M) and Mobiles ($25.34M) are the highest revenue contributors.
- **Retention Crisis:** The business has an extremely low customer retention rate. Only **5.49%** of the customer base (52 out of 947 customers) placed more than one order during the 12-month period. 
- **Customer Concentration:** The top **20.1% of customers** (190 High-Value tier) generate **47.60%** ($66.35M) of total revenue. This high concentration highlights the importance of retaining top-tier buyers.
- **Regional Strength:** Patna ($19.29M) and Kolkata ($18.88M) are the leading revenue-generating cities, followed closely by Bengaluru and Mumbai.

---

## 2. Dataset Overview & Data Quality Assessment
The dataset consists of **1,000 records** representing transactions between **January 1, 2025** and **January 1, 2026** (with 5 records occurring on the final day).

### Data Quality Findings:
1.  **Missing Customer Ages:** 20 records (2.0%) are missing values in the `Age` column. These records have been grouped into an "Unknown" age category to maintain dataset integrity.
2.  **Missing Geographic Data:** 13 records (1.3%) are missing values in the `City` column, representing **$1.54M** in sales. These are grouped into "Unknown City" in the dashboards.
3.  **Order ID Anomaly:** The `Order_ID` `ORD100050` is duplicated across 9 different transactions with different customers, dates, products, and prices. In a real-world scenario, this suggests a system bug in the order numbering generator. For this analysis, each row is treated as a unique transaction.

---

## 3. Methodology
The analysis was performed using a multi-tool data pipeline:
- **Data Exploration & Cleaning:** Python (Pandas & NumPy) was used to parse dates, detect duplicate order IDs, handle missing values, and calculate cohort and segmentation matrices.
- **Advanced Modeling & Calculations:** DAX (Data Analysis Expressions) was developed to write modular, scalable measures within Power BI.
- **Interactive Visualizations:** Power BI Desktop was utilized to design a 4-page dashboard following a premium dark-mode aesthetic with clean layout hierarchy.

---

## 4. KPI Analysis (Core 5 Metrics)

Here we evaluate the 5 Core KPIs identified for the business, including their mathematical formulation, business importance, and insights:

### KPI 1: Total Sales
*   **Formula:** `Total Sales = SUM(Sales[Total_Sales])`
*   **Business Importance:** Represents gross revenue generated before expenses. It is the primary metric for tracking business growth, sales velocity, and market share.
*   **Actual Value:** **$139,399,439.65**
*   **Expected Insight:** Gauges seasonal sales patterns, peak quarters, and year-over-year growth trajectories.

### KPI 2: Total Orders (Transactions)
*   **Formula:** `Total Orders = DISTINCTCOUNT(Sales[Order_ID])` (Evaluates to 992) or `Total Transactions = COUNTROWS(Sales)` (Evaluates to 1,000).
*   **Business Importance:** Tracks order processing volume, logistics workloads, and general transaction frequency.
*   **Actual Value:** **992 Unique Orders** (1,000 Total Transactions)
*   **Expected Insight:** Helps determine purchase frequency trends and operational capacity requirements.

### KPI 3: Average Order Value (AOV)
*   **Formula:** `Average Order Value = DIVIDE([Total Sales], [Total Orders], 0)`
*   **Business Importance:** A high AOV indicates effective cross-selling, upselling, or premium product positioning. Increasing AOV is often cheaper than acquiring new customers.
*   **Actual Value:** **$140,523.63** (Based on 992 unique orders) or **$139,399.44** (Per transaction)
*   **Expected Insight:** Measures the average spending capacity of the customer base.

### KPI 4: Total Quantity Sold
*   **Formula:** `Total Quantity Sold = SUM(Sales[Quantity])`
*   **Business Importance:** Crucial for supply chain, warehousing, inventory turnover rates, and logistics planning.
*   **Actual Value:** **5,435 units**
*   **Expected Insight:** Evaluates which categories move the highest volume, highlighting potential supply chain bottlenecks.

### KPI 5: Revenue per Customer
*   **Formula:** `Revenue per Customer = DIVIDE([Total Sales], DISTINCTCOUNT(Sales[Customer_ID]), 0)`
*   **Business Importance:** Represents the average value a customer brings to the brand during their relationship (Customer Lifetime Spend). Higher value justifies higher Customer Acquisition Costs (CAC).
*   **Actual Value:** **$147,201.10**
*   **Expected Insight:** Highlights customer loyalty. If this number is very close to AOV, it signifies a low-retention model. (Indeed, $147k Lifetime vs $140k AOV confirms that most customers buy only once).

---

## 5. Deep-Dive Analysis

### A. Cohort Retention Analysis
A cohort analysis was performed by grouping customers based on the month of their first purchase. The matrix tracks how many of these customers returned in subsequent months.

| Cohort Month | Cohort Size (M0) | Month 1 (M1) | Month 2 (M2) | Month 3 (M3) | Month 4 (M4) | Month 5 (M5) | Month 6 (M6) | Month 7 (M7) | Month 8 (M8) | Month 9 (M9) | Month 10 (M10) | Month 11 (M11) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **2025-01** | 76 | 1 (1.3%) | 0 (0.0%) | 1 (1.3%) | 1 (1.3%) | 0 (0.0%) | 0 (0.0%) | 0 (0.0%) | 1 (1.3%) | 1 (1.3%) | 2 (2.6%) | 2 (2.6%) |
| **2025-02** | 85 | 0 (0.0%) | 1 (1.2%) | 0 (0.0%) | 0 (0.0%) | 0 (0.0%) | 0 (0.0%) | 1 (1.2%) | 0 (0.0%) | 1 (1.2%) | 0 (0.0%) | - |
| **2025-03** | 89 | 1 (1.1%) | 1 (1.1%) | 0 (0.0%) | 0 (0.0%) | 0 (0.0%) | 0 (0.0%) | 2 (2.2%) | 0 (0.0%) | 4 (4.5%) | - | - |
| **2025-04** | 77 | 0 (0.0%) | 1 (1.3%) | 0 (0.0%) | 0 (0.0%) | 0 (0.0%) | 0 (0.0%) | 0 (0.0%) | 1 (1.3%) | - | - | - |
| **2025-05** | 83 | 1 (1.2%) | 1 (1.2%) | 2 (2.4%) | 0 (0.0%) | 0 (0.0%) | 0 (0.0%) | 1 (1.2%) | - | - | - | - |

**Critical Churn Insights:**
1.  **Severe Immediate Drop-off:** In almost every cohort, Month 1 retention drops to **0.0% to 1.3%**. Customers are not making repeat purchases in their second month.
2.  **Fragmented Reactivation:** Small retention spikes occur 6 to 10 months after the initial purchase (e.g., Cohort 2025-03 has a 4.5% retention spike in Month 9). This indicates that the few customers who do return only do so for high-interval seasonal purchases.

### B. Funnel Analysis
We modeled the conversion funnel to identify structural drop-offs:

1.  **Total Customers Acquired:** 947 (100% of base)
2.  **Active Purchasers:** 947 (100% placed at least 1 order)
3.  **Repeat Buyers (2+ Orders):** 52 customers (**5.49%** of base) — **94.51% Drop-Off**
4.  **Power Buyers (3+ Orders):** 1 customer (**0.11%** of base) — **98.08% Drop-Off from Repeat Buyers**

**Funnel Opportunity:** The primary drop-off occurs between the 1st and 2nd purchase. A drop-off of 94.5% is extremely high and points to a lack of customer onboarding, post-purchase engagement, or subscription incentives.

### C. Customer Segmentation Analysis
Using revenue contribution quantiles based on unique customer spends (aggregating by `Customer_ID`), we categorized the 947 customers into value-based tiers:

1.  **High-Value Customers (Top 20% Spend):**
    - **Threshold:** Total Sales $\ge$ $242,002.14
    - **Customer Count:** 190 customers (20.1% of base)
    - **Sales Contribution:** **$66,350,105.15 (47.60% of total revenue)**
    - **Average spend:** $349,211.08 per customer
2.  **Medium-Value Customers (Middle 30% Spend):**
    - **Threshold:** Total Sales between $112,029.57 and $242,002.14
    - **Customer Count:** 284 customers (30.0% of base)
    - **Sales Contribution:** **$48,214,401.49 (34.59% of total revenue)**
    - **Average spend:** $169,769.02 per customer
3.  **Low-Value Customers (Bottom 50% Spend):**
    - **Threshold:** Total Sales $<$ $112,029.57
    - **Customer Count:** 473 customers (49.9% of base)
    - **Sales Contribution:** **$24,834,933.01 (17.82% of total revenue)**
    - **Average spend:** $52,505.14 per customer

---

## 6. Generate 10+ Business Insights

### 1. Electronics is the Growth Engine
Electronics generated **$50.78M** (36.43% of total revenue), making it the single largest category. Laptops ($25.44M) and Mobiles ($25.34M) performed almost identically, representing a balanced demand for both portable computing and smartphones.

### 2. High Concentration of Value
The High-Value customer segment (20.1% of customers, i.e., 190 customers) accounts for **47.60%** of total revenue. A loss of just 50 of these top customers would decrease overall sales by 12.5%, highlighting a vulnerability to high customer concentration.

### 3. Regional Revenue Leaders
Patna leads all cities with **$19.29M** (13.84% share), followed closely by Kolkata at **$18.88M** (13.55%) and Bengaluru at **$18.77M** (13.47%). These three cities generate over 40% of overall revenue, marking them as core metropolitan strongholds.

### 4. Severe Retention Churn
94.51% of customers purchase only once. The customer acquisition strategy is highly successful at pulling in new users, but the business fails to keep them engaged, indicating that growth is entirely dependent on continuous customer acquisition.

### 5. Demographics: Older Buyers Drive Sales
Adults (36-50) and Seniors (50+) contribute **60.25%** ($83.99M) of total sales. Youth (<25) contributes the least with **15.23%** ($21.23M). This shows that higher-income age brackets are the primary audience for the company's product line.

### 6. Balanced Gender Breakdown
Male customers contribute **51.98%** ($72.46M) while female customers contribute **48.02%** ($66.94M). This balanced distribution indicates that the product catalog has broad appeal across genders, and marketing campaigns should remain gender-neutral.

### 7. Seasonal Peaks in March and June
Sales peaked in March (**$13.06M**, 9.37% of annual sales) and June (**$12.91M**, 9.26% of annual sales). These spikes align with typical corporate purchasing cycles (fiscal year-end in March) and summer promotions.

### 8. Autumn Sales Slump
Sales hit a seasonal low in September (**$9.18M**, 6.59%) and August (**$9.45M**, 6.78%). These two months represents a significant drop from the yearly average of $11.62M, indicating a need for target clearances or seasonal sales campaigns.

### 9. Education Category is a Strong Runner-up
Education (Books) is the second-largest category, contributing **$25.03M** (17.96% share). It beats out everyday consumption categories like Grocery ($22.23M) and Fashion ($19.84M), indicating a highly educated customer demographic.

### 10. Low Density of Repeat Purchases
Out of the 52 repeat customers, 51 purchased exactly twice and only 1 purchased three times. Nobody purchased four or more times. The lack of a high-frequency buying segment indicates that products are treated as one-off purchases.

### 11. Impact of Missing Data
Geographic data is missing for 13 orders, accounting for **$1.54M** in sales. Ensuring the IT database captures the "City" field during checkout will prevent untracked revenue leakage.

---

## 7. Actionable Recommendations

### 1. Launch a Post-Purchase Retention Program
Since the greatest drop-off occurs immediately after the first order (94.5%), the company should implement an automated email/SMS marketing sequence:
- **Day 3:** Thank-you note and setup guide (specifically for Laptops/Mobiles).
- **Day 14:** Cross-category discount coupon (e.g., 15% off Books or Shoes).
- **Day 30:** NPS/Feedback survey to gauge satisfaction.

### 2. Implement a VIP Loyalty Club
Because the High-Value segment contributes 46.8% of sales, protect this group from churning. Create a invite-only VIP program offering:
- Free shipping on all orders.
- Early access to new product launches.
- Dedicated customer support.

### 3. Run Mid-Year Clearance Sales in August/September
Combat the late-summer/autumn sales slump by introducing a "Back to School" or "Pre-Festive" promotion in August and September. Since Books (Education) and Laptops (Electronics) are top sellers, bundle them together for students.

### 4. Focus Marketing Spend on Patna, Kolkata, and Bengaluru
Reallocate marketing budget from lower-performing cities (such as Gaya and Pune) to high-performing metros. Establish regional fulfillment centers in Patna and Bengaluru to reduce shipping times and increase satisfaction.

### 5. Standardize Order ID Generation (Data Governance)
Address the database anomaly where `ORD100050` was duplicated 9 times. The IT department must implement strict database constraints (Primary Key validation) on the sales database to prevent future transaction ID collisions.

---

## 8. Conclusion
The business has achieved a robust sales volume of $139.4M, led by premium Electronics and metropolitan centers. However, the current sales model is inefficient due to its heavy reliance on continuous customer acquisition. By transitioning from a transactional mindset to a customer-retention model—focusing on loyalty programs, post-purchase pathways, and seasonal promotions—the company can stabilize revenue and significantly lower acquisition costs.
