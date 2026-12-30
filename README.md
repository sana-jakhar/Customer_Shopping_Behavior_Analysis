# Customer Shopping Behavior Analysis

End-to-end analysis of customer shopping behavior using **Python, PostgreSQL (SQL) and Power BI**.

## Project Overview

This project analyses 3,900 retail customer transactions to understand spending patterns, the impact of subscriptions and discounts, customer loyalty, and which products and age groups drive revenue. The data is cleaned in Python, loaded into PostgreSQL for SQL analysis, and presented in an interactive Power BI dashboard.

## Business Questions

- How much revenue do male and female customers generate?
- Do subscribed customers spend more than non-subscribers?
- Which products have the highest ratings and the highest discount rates?
- How are customers split into New, Returning and Loyal segments?
- Which products sell best in each category?
- Which age groups contribute the most revenue?

## Tools Used

| Tool | Purpose |
|---|---|
| Python (pandas, SQLAlchemy) | Data cleaning, feature creation, loading data into PostgreSQL |
| PostgreSQL / SQL | Business analysis queries (aggregations, CTEs, window functions) |
| Power BI | Interactive dashboard |

## Dataset

`00_Dataset.csv`: 3,900 records and 18 columns covering customer demographics, items purchased, purchase amount, review rating, subscription status, shipping type, discount usage and purchase history. The dataset was provided with the tutorial used for this project.

## Project Workflow

1. **Python:** cleaned the data, created features such as `age_group` and `purchase_frequency_days`, and loaded the table into PostgreSQL.
2. **SQL:** answered 10 business questions using `GROUP BY`, `CASE`, CTEs and window functions.
3. **Power BI:** built an interactive dashboard with KPI cards, charts and slicers.

## Key Insights

- The business has **3,900 customers**, an average purchase of **$59.76** and an average review rating of **3.75**.
- **Male customers generate about $158K** in revenue vs about $75K from female customers (roughly two-thirds of the total).
- **Clothing is the top category**, with about $104K in revenue and 1,737 purchases. Outerwear is the lowest, at about $19K.
- **Only 27% of customers are subscribers**, and they spend about the same per purchase as non-subscribers ($59.49 vs $59.87), so subscriptions are not driving higher spend.
- **Young Adults bring in the most revenue** ($62K), but the four age groups are close ($56K–$62K).
- **About 80% of customers are Loyal** (more than 10 previous purchases), and only about 2% are New.
- **Hats, Sneakers and Coats have the highest discount rates**, with roughly half of their purchases discounted.
- The highest-rated items are **Gloves, Sandals and Boots** (about 3.8 out of 5).

## Business Recommendations

- **Review the subscription benefits**, since subscribers do not spend more per purchase than non-subscribers.
- **Check whether heavy discounting pays off** on Hats, Sneakers and Coats, where about half of all purchases are discounted.
- **Focus stock and promotions on Clothing**, the category that brings in the most revenue.
- **Look for ways to attract more female customers**, who generate about a third of revenue.

## Dashboard Preview

![Customer Behavior Dashboard](Dashboard_Screenshot.png)

The dashboard includes slicers for subscription status, gender, category and shipping type.

## Repository Structure

```
├── 00_Dataset.csv
├── 01_Python_Analysis.ipynb
├── 02_SQL_Queries.sql
├── 03_Power_BI_Dashboard.pbix
├── Dashboard_Screenshot.png
└── README.md
```

## How to Run

1. Run `01_Python_Analysis.ipynb` to clean the data and load the `customer` table into PostgreSQL (the notebook reads `00_Dataset.csv`; update the connection details in the notebook).
2. Run the queries in `02_SQL_Queries.sql` on that table.
3. Open `03_Power_BI_Dashboard.pbix` in Power BI Desktop.

## Limitations

- The dataset is a practice dataset provided with the tutorial, so the findings illustrate the analysis and don't describe a real business.

## Learning Reference

Completed as a hands-on practice project by following a YouTube tutorial.
