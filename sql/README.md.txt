
# Distribution Intelligence & Loss Prevention System

## Project Overview

This project uses PostgreSQL and SQL to analyse the operations of a fictional beverage distribution business in Kenya.

The goal is to turn operational data into useful business insights that can help management monitor revenue, payments, inventory, deliveries, customers, suppliers, and product performance.

The project uses synthetic data created for portfolio and learning purposes. It does not contain real customer or company records.

## Business Problems

The analysis focuses on the following business questions:

1. How much revenue does the business generate?
2. How much money has been collected, and how much remains outstanding?
3. Which products generate the highest revenue and profit?
4. Where might inventory losses or stock shortages occur?
5. Which deliveries are late or expensive?
6. Which customers generate the most revenue?
7. Which suppliers have delivery delays or quantity shortfalls?

## Tools and Technologies

- PostgreSQL
- pgAdmin 4
- SQL
- GitHub
- CSV datasets

## Database Structure

The database contains 11 relational tables:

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

The project includes scripts covering:

- Database schema creation
- Data quality checks
- Revenue analysis
- Payment analysis
- Inventory analysis
- Delivery analysis
- Customer analysis
- Supplier analysis
- Product analysis

## Project Folder Structure

```text
Distribution-Intelligence-SQL-Project/
│
├── README.md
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
├── data/
├── results/
└── screenshots/
```

## Data Integrity

Initial validation checks were performed on selected relationships between orders, order items, payments, deliveries, and inventory movements.

The results of these checks will be documented in the project as validation is completed.

## Project Status

SQL database setup, CSV imports, and the initial analysis scripts have been prepared.

Further validation, business insight documentation, and reporting will be added as the project develops.

## Disclaimer

This is a portfolio project using synthetic data. The business, transactions, and operational records are fictional.
