# Power BI Dashboard Visual Mapping Table

This document details the configuration and architecture of the interactive Power BI dashboard. It maps every visual on the four pages of the dashboard to its visual type, fields used, DAX measures, and business purpose.

---

## Page 1: Executive Summary
**Purpose:** Provides C-suite executives and managers with an at-a-glance view of overall sales performance, seasonal trends, product category splits, and geographical revenue distribution.

| Visual Name | Visual Type | Fields Used | DAX Measure Used | Business Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Total Sales Card** | Card | - | `[Total Sales]` | Displays total gross revenue generated to monitor top-line sales growth. |
| **Total Orders Card** | Card | - | `[Total Orders]` | Displays the total number of unique customer orders to track transaction volume. |
| **AOV Card** | Card | - | `[Average Order Value]` | Monitors average spending per order to evaluate price positioning and upselling success. |
| **Quantity Sold Card** | Card | - | `[Total Quantity Sold]` | Tracks the physical volume of units shipped and inventory movement. |
| **Revenue per Customer Card** | Card | - | `[Revenue per Customer]` | Measures the average customer lifetime spend to track acquisition efficiency and customer value. |
| **Sales Trend Line Chart** | Line Chart | **X-Axis:** `Calendar[Year Month]`<br>**Y-Axis:** Sales | `[Total Sales]`, `[Sales MoM Growth %]` (Tooltip) | Shows seasonal patterns and monthly revenue fluctuations to spot growth periods. |
| **Category Sales Donut** | Donut Chart | **Legend:** `Sales[Category]`<br>**Values:** Sales | `[Total Sales]`, `[Category Contribution %]` | Analyzes category market share to assist in product mix planning and inventory allocation. |
| **Top Cities by Sales** | Clustered Bar Chart | **Axis (Y):** `Sales[City]`<br>**Values (X):** Sales | `[Total Sales]` | Ranks cities by revenue to identify geographic strongholds and direct local marketing spend. |

---

## Page 2: Customer Analytics
**Purpose:** Explores customer demographics, identifies high-value segments, and tracks customer loyalty/retention metrics.

| Visual Name | Visual Type | Fields Used | DAX Measure Used | Business Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Customer Segments Table** | Matrix | **Rows:** `Sales[Segment]` | `[Total Customers]`, `[Total Sales]`, `[Customer Contribution %]` | Evaluates the concentration of revenue. Identifies the High Value segment (46.8% revenue from 21.1% customers). |
| **Sales by Age Group** | Clustered Column Chart | **Axis (X):** `Sales[Age_Group]` | `[Total Sales]` | Analyzes purchasing power across generations. Shows that Adults (36-50) and Seniors (50+) lead revenue. |
| **Gender Revenue Split** | Donut Chart | **Legend:** `Sales[Gender]`<br>**Values:** Sales | `[Total Sales]` | Evaluates gender-based buying preferences to align marketing creative and messaging. |
| **Repeat Customer Rate Card** | KPI / Card | - | `[Repeat Customer Rate %]`, `[Repeat Customers Count]` | Tracks brand loyalty and customer retention. Highlights a key growth area (current rate is 5.49%). |
| **Repeat Customer Details** | Table | **Columns:** `Customer_ID`, `Customer_Name`, City, Segment | `[Total Orders]`, `[Total Sales]` | Generates a contact list of loyal customers (purchased 2+ times) for VIP loyalty campaigns. |

---

## Page 3: Product Analytics
**Purpose:** Provides a deep-dive into individual product performance, pricing elasticity, and category transaction statistics.

| Visual Name | Visual Type | Fields Used | DAX Measure Used | Business Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Top Products by Sales** | Clustered Bar Chart | **Axis (Y):** `Sales[Product]` | `[Total Sales]` | Ranks individual products. Highlights that Laptops ($25.4M) and Mobiles ($25.3M) drive the bulk of sales. |
| **Category & Product Matrix** | Matrix | **Rows:** `Sales[Category]` > `Sales[Product]` | `[Total Sales]`, `[Total Quantity Sold]`, `[Category Contribution %]` | Drill-down grid to review product details within each category, monitoring margins and inventory volume. |
| **Price vs Quantity Scatter** | Scatter Plot | **Details:** `Sales[Product]`<br>**X-Axis:** `Sales[Unit_Price]` (Avg)<br>**Y-Axis:** Quantity | `[Total Quantity Sold]` | Evaluates price elasticity. Shows whether higher-priced items experience drop-offs in units sold. |
| **Quantity by Category** | Treemap | **Group:** `Sales[Category]`<br>**Values:** Quantity | `[Total Quantity Sold]` | Visualizes physical volume distribution across categories to optimize warehouse logistics. |

---

## Page 4: Deep Dive Insights
**Purpose:** Addresses retention trends using cohort analysis, uncovers multivariate revenue drivers, and lists operational recommendations.

| Visual Name | Visual Type | Fields Used | DAX Measure Used | Business Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Cohort Retention Matrix** | Matrix | **Rows:** `Sales[First_Purchase_Month]` (Cohort)<br>**Columns:** `Calendar[Cohort_Index]` (Months)<br>**Values:** Retention Rate | `[Cohort Retention Rate %]` | Maps customer lifetime behavior and churn. Shows a critical drop-off in Month 1 for all acquisition months. |
| **Waterfall Revenue Drivers** | Waterfall Chart | **Category:** `Sales[City]` or `Sales[Category]` | `[Total Sales]` | Explains how cumulative variances across dimensions sum up to total revenue. |
| **Key Influencers Visual** | Key Influencers | **Analyze:** `[Total Sales]` (High)<br>**Explain By:** `City`, `Category`, `Gender`, `Age_Group` | - | Automated ML visual that explains which customer attributes (e.g., Category = Electronics) drive high sales. |
| **Recommendations Panel** | Text Box / Smart Narrative | - | - | Integrates qualitative recommendations directly into the dashboard context to guide decision-makers. |

---

## Dashboard Styling & Color System
To achieve a premium, high-end feel that immediately "wows" the user, the dashboard is designed with a **Deep Charcoal & Amber Accent (Dark Mode)** theme:

- **Background Color:** `#121214` (Deep Matte Black/Charcoal)
- **Visual Containers:** `#1E1E24` (Semi-dark card background) with 4px border radius and a 1px subtle outline border of `#2C2C35`.
- **Accent Primary (KPI Highlights, Selected Elements):** `#FFB703` (Warm Gold/Amber)
- **Secondary Accent (Data Points, Line Charts):** `#00B4D8` (Cool Cyan)
- **Typography:** `Outfit` or `Segoe UI Semibold` for Headers, `Segoe UI` for Data labels.
- **Visual Spacing:** Minimum 12px padding between cards to provide breathing room and prevent clutter.
