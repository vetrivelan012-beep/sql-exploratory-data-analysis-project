# SQL Exploratory Data Analysis & Advanced Analytics Project

Exploratory data analysis (EDA) and advanced analytics in T-SQL on a sales data mart. The project starts by exploring the database, dimensions, dates and measures, then moves to trend, cumulative, performance, part-to-whole and segmentation analysis, and ends with two reports: one for customers and one for products.

## Project Overview

- **Goal:** Understand the sales data, answer business questions with SQL, and turn the results into customer and product reports
- **Tools:** SQL Server, T-SQL
- **Techniques:** aggregations, window functions, CTEs, CASE-based segmentation, report views

## Data Source

The datasets are the **gold layer** of my [SQL Data Warehouse Project](https://github.com/vetrivelan012-beep/sql-data-warehouse-project), exported as CSV files:

| File | Contents |
|---|---|
| `gold.dim_customer.csv` | Customer details (country, gender, marital status, birth date) |
| `gold.dim_products.csv` | Product details (category, sub-category, cost, product line) |
| `gold.fact_sales.csv` | Sales transactions (order, ship and due dates, sales amount, quantity, price) |

The files are in [`datasets/`](datasets). The data model is a star schema: one fact table (`fact_sales`) linked to two dimensions through surrogate keys.

## Part 1: Exploratory Data Analysis

Scripts in [`scripts/Exploratory Data Analysis`](scripts/Exploratory%20Data%20Analysis):

| Step | Script | What it explores |
|---|---|---|
| 1 | `#1 DATABASE EXPLORATION.sql` | Tables and columns in the database |
| 2 | `#2 DIMENSIONS EXPLORATION.sql` | Distinct values in the dimensions (countries, categories, products) |
| 3 | `#3 DATE EXPLORATION.sql` | The time range of the data |
| 4 | `#4 MEASURES EXPLORATION.sql` | Key measures such as total sales, quantity and number of orders |
| 5 | `#5 MAGNITUDE ANALYSIS.sql` | Measures compared across dimensions (for example, sales by country or category) |

## Part 2: Advanced Data Analytics

Scripts in [`scripts/advanced data analytics`](scripts/advanced%20data%20analytics):

| Step | Script | What it answers |
|---|---|---|
| 1 | `#1 Change-Over-Time (Trends).sql` | How do sales change over time? |
| 2 | `#2 CUMULATIVE ANALYSIS.sql` | What are the running totals and moving averages? |
| 3 | `#3 PERFORMANCE ANALYSIS.sql` | How does performance compare with the average or the previous period? |
| 4 | `#4 PART-TO-WHOLE (PROPORTIONAL).sql` | Which categories contribute most to total sales? |
| 5 | `#5 DATA SEGMENTATION.sql` | How can customers and products be grouped into segments? |
| 6 | `#6 CUSTOMER REPORT.sql` | Final report: key customer metrics and behavior |
| 7 | `#7 PRODUCT REPORT.sql` | Final report: key product metrics and performance |

## Final Reports

The project ends with two reports that bring the earlier analysis together:

- **Customer report:** consolidates customer metrics and segments in one place
- **Product report:** consolidates product metrics and performance in one place

## Key Findings

> Add 2 to 3 findings from your reports, for example: the top-selling category, the country with the highest sales, or the share of sales from your top customers.

## Repository Structure

```
sql-exploratory-data-analysis-project/
├── datasets/
│   ├── gold.dim_customer.csv
│   ├── gold.dim_products.csv
│   └── gold.fact_sales.csv
├── scripts/
│   ├── Exploratory Data Analysis/    # database, dimensions, dates, measures, magnitude
│   └── advanced data analytics/      # trends, cumulative, performance, part-to-whole,
│                                     # segmentation, customer and product reports
├── LICENSE
└── README.md
```

## How to Run

1. Install SQL Server and SQL Server Management Studio (SSMS)
2. Import the three CSV files from `datasets/` into a database (or restore the gold layer from the [SQL Data Warehouse Project](https://github.com/vetrivelan012-beep/sql-data-warehouse-project))
3. Run the scripts in `scripts/Exploratory Data Analysis` in order, #1 to #5
4. Run the scripts in `scripts/advanced data analytics` in order, #1 to #7

## Skills Demonstrated

- Exploratory data analysis in SQL
- Aggregations and window functions
- Trend, cumulative and performance analysis
- Part-to-whole analysis and customer and product segmentation
- Building analytical reports from a star schema

## License

This project is licensed under the [MIT License](LICENSE).

## Author

**Arul Vetrivelan**
Aspiring Data Engineer / Data Analyst, Singapore
GitHub: [vetrivelan012-beep](https://github.com/vetrivelan012-beep)
