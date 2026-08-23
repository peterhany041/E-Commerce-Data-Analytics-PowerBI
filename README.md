# 📊 E-Commerce Data Analytics & Executive Dashboard

An end-to-end data analytics project transforming raw transaction data into strategic insights using **Python** for Data Cleaning & EDA and **Power BI** for interactive business intelligence dashboards.

---

## 📌 Project Overview
This project analyzes comprehensive e-commerce transaction records to optimize revenue strategies, evaluate customer retention, and track top-performing products. 

### Key Performance Indicators (KPIs):
- **Total Revenue:** $8.89M (+18.4% vs Previous Period)
- **Total Orders:** 19K
- **Total Units Sold:** 5M
- **Repeat Customer Rate:** 65.58%
- **Top Sales Region:** United Kingdom ($7.3M)

---

## 🛠️ Data Pipeline & Technical Workflow

### 1. Data Cleaning & Preprocessing (Python / Pandas)
Raw data contained missing values, cancelled orders, and non-product service logs. Key processing steps:
- **Refunds & Cancellations:** Filtered negative quantities and prices to compute accurate **Net Revenue**.
- **Administrative SKUs Removed:** Excluded non-item categories like `POSTAGE`, `Manual`, `BANK CHARGES`, and `D`.
- **Missing Value Handling:** Addressed missing `CustomerID` and `Description` records cleanly without distorting financial metrics.
- **Feature Engineering:** Segmented order values into tiers (`Low`, `Medium`, `High Value`) and created custom price ranges.

### 2. Interactive Data Visualization (Power BI & DAX)
The Power BI solution consists of a dynamic 4-page executive report:
1. **Sales Overview:** High-level executive KPIs, weekly sales breakdown, and geographical performance.
2. **Revenue Analysis:** Monthly revenue vs units sold trend, order value tier distribution, and revenue concentration.
3. **Customer Analysis:** Active customer growth trends, customer loyalty metrics (ARPU, Repeat Rate), and top account revenues.
4. **Product Analysis:** Product price range distribution, volume vs revenue performance scatter charts, and top product identifiers.

---

## 💡 Strategic Business Insights
- **Revenue Driver:** High-value orders ($> \$500$) account for **62%** of total business revenue.
- **Peak Engagement:** **Thursday** generates the highest sales volume ($1.97M), serving as the optimal target day for marketing campaigns.
- **Customer Retention:** A strong **65.58% repeat rate** with an average of **4.27 orders per customer**, signaling strong brand loyalty.

---

## 💻 Tech Stack
- **Languages:** Python (Pandas, NumPy)
- **Business Intelligence:** Power BI Desktop, DAX, Power Query
- **Version Control:** Git, GitHub
