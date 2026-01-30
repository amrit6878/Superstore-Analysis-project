# 🛒 Superstore Data Analysis on AWS

## 📌 Project Overview

This project demonstrates an end-to-end **cloud-based data analytics pipeline** using AWS services.
The objective is to analyze Superstore sales data and generate actionable business insights using **serverless analytics tools**.

The project covers data ingestion, cataloging, querying, and visualization—similar to real-world data analytics workflows used in enterprises.

---

## 🏗️ Architecture

```
Superstore CSV Dataset
        ↓
Amazon S3 (Data Storage)
        ↓
AWS Glue Crawler (Schema Inference)
        ↓
AWS Glue Data Catalog
        ↓
Amazon Athena (SQL Analysis)
        ↓
Amazon QuickSight (Dashboards & KPIs)
```

---

## 🧰 Tech Stack

* **Amazon S3** – Cloud data storage
* **AWS Glue** – Data catalog & crawler
* **Amazon Athena** – Serverless SQL query engine
* **AWS QuickSight** – Data visualization & dashboards
* **SQL** – Data analysis and transformation

---

## 📂 Dataset

**Source:** Superstore Sales Dataset (CSV)

**Key Columns:**

* Order ID
* Order Date
* Ship Date
* Customer Name
* Segment
* Region / State / City
* Category / Sub-Category
* Sales
* Profit
* Quantity
* Discount

---

## ⚙️ Implementation Steps

### 1️⃣ Data Ingestion

* Uploaded raw Superstore CSV data into an **Amazon S3 bucket**.
* Organized data using a structured folder hierarchy.

### 2️⃣ Data Cataloging

* Created an **AWS Glue Crawler** to automatically infer schema.
* Generated tables in **AWS Glue Data Catalog**.

### 3️⃣ Data Analysis

* Queried the data using **Amazon Athena**.
* Performed data type casting and date parsing to handle schema inference issues.
* Executed analytical SQL queries for trends and KPIs.

### 4️⃣ Data Visualization

* Connected Athena to **AWS QuickSight**.
* Built interactive dashboards with KPIs and charts.

---

## 📊 Sample SQL Queries

### Monthly Sales Trend

```sql
SELECT 
    date_format(
        CAST(order_date AS DATE),
        '%Y-%m'
    ) AS month,
    ROUND(SUM(sales), 2) AS total_sales
FROM raw_data
GROUP BY 1
ORDER BY 1;
```

### Sales by Category

```sql
SELECT 
    category,
    ROUND(SUM(sales), 2) AS total_sales
FROM raw_data
GROUP BY category
ORDER BY total_sales DESC;
```

---   etc.

## 📈 Dashboard Insights

* Technology category generates the highest revenue
* Western region shows strong profitability
* Higher discounts negatively impact profit margins
* Sales peak during year-end months (seasonality)
* A small number of customers contribute a large share of revenue

---

## 🧠 Key Learnings

* Implemented a **serverless analytics pipeline** on AWS
* Learned how Glue crawlers infer schemas from CSV files
* Handled real-world data issues like string-based date columns
* Used Athena SQL for analytical querying
* Built business-focused dashboards in QuickSight

---

## 🚀 Future Enhancements

* Partition S3 data by year/month for performance optimization
* Create Glue ETL jobs for data cleaning and transformation
* Build an analytics-ready fact table
* Add automated crawler schedules
* Implement cost optimization strategies

---

## 📬 Contact - asinghbaraura.123@gmail.com

Feel free to connect with me for feedback, improvements, or collaboration.

