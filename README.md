# Customer Behaviour Analysis

An end-to-end retail analytics project analyzing customer purchasing behavior, revenue drivers, and customer segmentation across 3,900+ customers using Python, SQL, and Power BI.

---

## Dashboard Preview

![Dashboard](images/dashboard_preview.png)

---

## Business Problem

Retail companies collect large volumes of customer transaction data, but without proper analysis it is difficult to understand:

- Which customers generate the most revenue?
- Which product categories drive sales?
- How do customer demographics affect purchasing behavior?

---

## Key Findings

| Metric | Value |
|---|---|
| Customers Analyzed | 3,900+ |
| Average Purchase Value | $59.76 |
| Top Category Revenue | $104K (Clothing) |
| Subscription Rate | 27% |
| Loyal Customers | 79.9% |
| Returning Customers | 17.97% |
| New Customers | 2.13% |

---

## Tech Stack

| Layer | Tools |
|---|---|
| Data Cleaning | Python, Pandas, NumPy |
| Data Analysis | SQL |
| Data Visualization | Power BI |

---

## Project Structure

```
Customer-Behaviour-Analysis/
├── data/
│   ├── customer_behavior_raw.csv
│   └── customer_behavior_cleaned.csv
├── notebooks/
│   └── customer_behavior.ipynb
├── sql/
│   └── customer_behavior_queries.sql
├── dashboards/
│   └── Customer Behavior Dashboard.pbix
├── images/
│   └── dashboard_preview.png
├── .gitignore
└── README.md
```

---

## Analysis Phases

### Phase 1 — Data Cleaning (Python)
Cleaned raw customer transaction data using Python and Pandas:
- Removed duplicate records
- Handled missing values
- Standardized categorical data (gender, season, shipping type)
- Prepared dataset for SQL analysis

### Phase 2 — Business Analysis (SQL)
Generated key business insights using SQL queries:
- Revenue by product category
- Customer segmentation by loyalty status
- Sales by age group
- Average purchase value analysis

```sql
SELECT category, SUM(purchase_amount) AS revenue
FROM sales
GROUP BY category
ORDER BY revenue DESC;
```

### Phase 3 — Data Visualization (Power BI)
Built an interactive Power BI dashboard with:
- Customer KPI metrics (total customers, avg purchase, top category)
- Revenue by category breakdown
- Customer segmentation (Loyal / Returning / New)
- Age group purchasing trends

**Interactive Filters:** Gender · Season · Subscription Status · Shipping Type

---

## Key Insights

**Revenue by Category:**
1. Clothing — $104K
2. Accessories — $74K
3. Footwear — $36K
4. Outerwear — $19K

**Customer Trends:**
- Young adults generate the highest revenue
- Middle-aged customers show strong purchase frequency
- 79.9% of customers are loyal — strong retention base

---

## Business Recommendations

- Increase marketing focus on **young adult customers** — highest revenue segment
- Promote **clothing category bundles** — top revenue driver at $104K
- Improve **subscription adoption** (currently 27%) through targeted campaigns

---

## Data Source

Kaggle — [Shopping Trends Dataset](https://www.kaggle.com/datasets/iamsouravbanerjee/customer-shopping-trends-dataset)

---

## Author

**Aniket Jaiswal**
Final-year B.Tech (AI/ML) | KIPM College of Engineering & Technology

[![GitHub](https://img.shields.io/badge/GitHub-AJaniket2003-black?logo=github)](https://github.com/AJaniket2003)
