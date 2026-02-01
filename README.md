# Instacart-Market-Basket-Analysis

🛒 Instacart Market Basket Analysis

A clean, industry-style data analysis project using the Instacart grocery dataset. This project focuses on data cleaning, merging multiple CSV files, exploratory analysis, and deriving business insights — exactly how real data projects are built.

📌 Project Objective

To analyze customer purchase behavior and product demand by:

Building a master dataset from multiple relational CSV files

Understanding reorder patterns

Identifying popular products, aisles, and departments

Practicing real-world data engineering + analysis workflow

🗂️ Dataset Used

Instacart Market Basket Analysis (Kaggle)
The dataset consists of multiple interconnected CSV files:

orders.csv

order_products__prior.csv

order_products__train.csv

products.csv

aisles.csv

departments.csv

These files simulate a production-level relational database.

🏗️ Project Structure

instacart-market-basket-analysis/
│
├── data/
│ ├── aisles.csv
│ ├── departments.csv
│ ├── products.csv
│ ├── orders.csv
│ ├── order_products__prior.csv
│ └── order_products__train.csv
│
├── notebooks/
│ └── instacart_analysis.ipynb
│
├── report/
│ └── report.txt
│
└── README.md

🛠️ Tools & Technologies

Python 3

Pandas – data manipulation

NumPy – numerical operations

Jupyter Notebook – analysis workflow

🔄 Workflow Summary

Load multiple CSV files safely (handling bad rows)

Clean column types and missing values

Normalize data types for reliable joins

Merge tables to create a master dataset

Perform exploratory analysis

Generate insights and document findings

📊 Key Insights (High-Level)

A small percentage of products account for a large share of reorders

Reorder behavior is consistent across specific aisles

Customers show habitual buying patterns rather than random purchases

🎯 Learning Outcomes

Handling real-world messy CSV files

Debugging Pandas merge and parsing errors

Designing an industry-ready data project

Understanding relational datasets

🚀 Future Improvements

Feature engineering for ML models

Customer segmentation

Market basket association rules (Apriori)

Visualization dashboard

📎 Credits

Dataset provided by Instacart via Kaggle.