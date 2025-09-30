# task6
📊 Task 6 – Sales Trend Analysis

🔹 Objective

Analyze monthly revenue and order volume from the online_sales dataset using SQL aggregations.


---

🔹 Dataset

Table Name: sales_analysis

Columns Used:

order_date (DATE)

amount (NUMERIC)

order_id (INTEGER)

product_id (INTEGER)




---

🔹 SQL Queries

1️⃣ Monthly Revenue & Order Volume

SELECT 
    EXTRACT(YEAR FROM order_date) AS year,
    EXTRACT(MONTH FROM order_date) AS month,
    SUM(amount) AS monthly_revenue,
    COUNT(DISTINCT order_id) AS order_volume
FROM online_sales
GROUP BY year, month
ORDER BY year, month;

2️⃣ Top 3 Months by Sales

SELECT 
    EXTRACT(YEAR FROM order_date) AS year,
    EXTRACT(MONTH FROM order_date) AS month,
    SUM(amount) AS monthly_revenue
FROM online_sales
GROUP BY year, month
ORDER BY monthly_revenue DESC
LIMIT 3;


---

🔹 Key Learnings

How to group data by month and year.

Difference between COUNT(*) vs COUNT(DISTINCT).

Using aggregate functions like SUM(), COUNT(), AVG().

Handling NULL values in aggregates.

Difference between GROUP BY and ORDER BY.

Getting top N results using ORDER BY ... LIMIT.



---
