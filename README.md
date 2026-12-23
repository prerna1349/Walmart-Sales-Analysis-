Walmart Sales Analysis | SQL & Tableau

## Project Overview

This project analyzes Walmart sales data to understand business performance, customer purchasing patterns, and product trends. Using **MySQL for data preparation and exploratory data analysis (EDA)** and **Tableau Public for data visualization**, the project transforms raw sales data into meaningful insights that can support business decision-making.

The analysis focuses on key performance indicators, monthly sales trends, product performance, branch-level performance, and customer purchasing behavior.

**View the Live Interactive Dashboard:
** [Click Here](https://public.tableau.com/app/profile/prerna.rani2527/viz/WalmartSalesDashboard_17979611688790/SalesDashboard?publish=yes)

## Business Objectives

The primary objective is to evaluate sales performance and identify patterns that can help improve business operations.

Key objectives include:

1. Analyze overall sales, profit, quantity sold, and order volume.
2. Identify monthly sales trends and changes in performance.
3. Evaluate sales distribution across different states and branches.
4. Identify top-performing products and product categories.
5. Understand customer purchasing patterns across different segments.
6. Develop an interactive dashboard to communicate findings effectively.

## Tools & Technologies

- MySQL: Data cleaning, data transformation, exploratory data analysis, aggregations, subqueries, and window functions.
- Tableau Public: Interactive dashboards, calculated fields, KPI visualization, charts, and geographical analysis.
- Microsoft Excel / CSV: Dataset inspection and initial data handling.
- GitHub: Project documentation and version control.

## Dataset

The project uses a Walmart sales dataset containing **1,000 sales records** with information about:

- Invoice ID and branch details
- City and state
- Customer type and gender
- Product name and product line
- Unit price and quantity
- Tax, total sales, and cost of goods sold
- Gross income and gross margin percentage
- Date, time, and payment method
- Customer ratings

## SQL – Data Preparation & Analysis

MySQL was used to prepare the dataset and perform exploratory analysis to identify meaningful business patterns.

**Key SQL concepts applied:**

- Database and table creation
- Data import and validation
- Handling duplicate records and data inconsistencies
- Data transformation and feature engineering
- Conditional statements using `CASE WHEN`
- Aggregate functions such as `SUM()`, `AVG()`, and `COUNT()`
- Filtering and grouping using `WHERE`, `GROUP BY`, and `HAVING`
- Subqueries and Common Table Expressions (CTEs)
- Window functions and ranking
- Date and time-based analysis

The SQL analysis explores sales performance, customer segments, product performance, payment preferences, and branch-level trends.

## Tableau Dashboard

An interactive Tableau dashboard was developed to present key business metrics and sales insights in a visually accessible format.

**Dashboard Highlights:**

- KPI Overview: Total Sales, Total Profit, Number of Orders, and Total Quantity Sold.
- Monthly Sales Analysis: Visualizes monthly sales trends and fluctuations throughout the year.
- Sales by Region:** Geographical representation of sales distribution across states.
- Day-wise Sales: Analyzes sales contribution across different days of the week.
- Top Products: Highlights the best-performing products based on quantity sold.
- Top Performing Branches: Compares branches based on their sales performance.

The dashboard enables users to explore different aspects of business performance through interactive visualizations.

## Key Business Insights

The analysis helps evaluate:

1. Sales Trends: Identify months with stronger or weaker sales performance and understand changes in monthly revenue.
2. Regional Performance: Compare sales contributions across states to identify stronger markets and areas requiring further attention.
3. Product Performance: Identify products with higher sales volumes to support inventory and product planning.
4. Branch Performance: Compare branch-level results to understand differences in sales contribution.
5. Customer Behaviour: Examine purchasing patterns across customer types, gender, payment methods, and customer ratings.

These findings can help businesses make more informed decisions regarding inventory planning, product strategy, and sales performance monitoring.

