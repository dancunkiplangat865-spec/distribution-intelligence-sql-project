# Distribution Intelligence & Loss Prevention System

## Project Overview

The Distribution Intelligence & Loss Prevention System is a PostgreSQL-based data analytics project designed to investigate business performance, inventory losses, revenue leakage, supplier performance, and delivery efficiency in a simulated beverage distribution company operating in Kenya.

The project uses relational business data and SQL queries to transform raw operational records into useful business insights that can support better decision-making.

## Business Problems

The project investigates the following business challenges:

- Revenue performance and sales trends.
- Outstanding customer payments and payment status.
- Inventory movements, stock discrepancies, damages, and expiries.
- Delivery performance, delays, and transportation costs.
- Customer purchasing behaviour and profitability.
- Supplier reliability, delivery delays, and purchasing costs.
- Product and product category revenue and profitability.

## Database Structure

The PostgreSQL database contains 11 relational tables:

1. suppliers
2. customers
3. employees
4. vehicles
5. products
6. orders
7. order_items
8. payments
9. deliveries
10. inventory_movements
11. supplier_receipts

## SQL Analysis

The project includes 25 planned SQL analysis queries covering:

- Revenue analysis
- Payment analysis
- Inventory analysis
- Delivery analysis
- Customer analysis
- Supplier analysis
- Product analysis

SQL concepts applied include:

- SELECT and WHERE
- JOIN operations
- GROUP BY and ORDER BY
- Aggregate functions
- Common Table Expressions (CTEs)
- Date calculations
- CASE statements
- NULLIF
- Subqueries

## Tools and Technologies

- PostgreSQL
- pgAdmin 4
- SQL
- Microsoft Excel
- GitHub

## Project Structure

```text
Distribution-Intelligence-SQL-Project/
│
├── data/
│   └── Original CSV datasets
│
├── sql/
│   ├── 01_database_schema.sql
│   ├── 02_data_quality_checks.sql
│   ├── 03_revenue_analysis.sql
│   ├── 04_payment_analysis.sql
│   ├── 05_inventory_analysis.sql
│   ├── 06_delivery_analysis.sql
│   ├── 07_customer_analysis.sql
│   ├── 08_supplier_analysis.sql
│   └── 09_product_analysis.sql
│
├── results/
│   └── SQL query result CSV files
│
├── screenshots/
│   └── SQL query execution screenshots
│
└── README.md
```

## Dataset Information

The project uses simulated business data generated for educational and portfolio purposes. It does not contain confidential company or customer information.

The dataset represents a beverage distribution business operating in Kenya, with financial values represented in Kenyan Shillings (KES).

## Project Objectives

- Demonstrate practical PostgreSQL and SQL skills.
- Perform structured analysis of distribution operations.
- Identify potential revenue and inventory losses.
- Evaluate supplier and delivery performance.
- Generate business insights from relational datasets.
- Build a practical portfolio project demonstrating data analytics capabilities.

## Author

**Dancun Kiplangat**

Data Analyst | Business Intelligence | SQL | Power BI | Excel | Python

GitHub: https://github.com/dancunkiplangat865-spec

LinkedIn: https://linkedin.com/in/dancun-kiplangat-47782937b/
