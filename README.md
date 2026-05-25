# FLO E-Commerce Data Analysis with SQL 🚀

This repository contains advanced SQL queries used to analyze customer behavior, sales channels, and product performance for FLO, a leading e-commerce company.

## 📊 Business Problems Solved
In this project, I answered critical business questions including:
* **Customer Segmentation Prep:** Total revenue and order counts per customer.
* **Channel Performance:** Analyzing productivity (`VERIMLILIK`) based on `last_order_channel`.
* **String Manipulations:** Using `CROSS APPLY` and `STRING_SPLIT` to clean and parse multi-valued categorical columns like `store_type` and `interested_in_categories_12`.
* **Customer Lifetime Frequency:** Calculating average order intervals (`ALISVERIS_GUN_ORT`) for top-tier customers.

## 🛠️ Key SQL Techniques Used
* Aggregation Functions (`SUM`, `COUNT`, `ROUND`, `AVG`)
* Advanced Subqueries & Derived Tables
* String Parsing (`STRING_SPLIT`, `REPLACE`)
* Table Expressions (`CROSS APPLY`)
* Date Functions (`DATEDIFF`, `YEAR`)