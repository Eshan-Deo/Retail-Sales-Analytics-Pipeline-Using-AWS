# Retail Sales Analytics Pipeline on AWS

A complete end-to-end data engineering project that processes retail sales data using AWS managed services and visualizes the results in Tableau. Built as a hands-on project to learn cloud-based data engineering workflows.

---

## Project Overview

This project builds a retail sales analytics pipeline entirely on AWS — no custom code or APIs required. A raw retail dataset (CSV) is uploaded manually to Amazon S3, cataloged automatically with AWS Glue Crawler, cleaned and profiled using AWS Glue DataBrew, queried with Amazon Athena using SQL, and finally connected to Tableau Desktop for business intelligence dashboards.

**Tech Stack:**
- Amazon S3 (data lake storage — raw and cleaned zones)
- AWS Glue Crawler (automatic schema detection)
- AWS Glue Data Catalog (central metadata registry)
- AWS Glue DataBrew (visual data cleaning and profiling)
- Amazon Athena (serverless SQL querying on S3)
- Tableau Desktop (dashboards and visualizations)
- Dataset: Retail Sales CSV (Kaggle)

---

## ETL Pipeline

```
Raw CSV File (Local)
        |
        v
  [ Amazon S3 ]         <-- Upload raw CSV to s3://bucket/raw/
        |
        v
  [ Glue Crawler ]      <-- Scans S3, detects schema automatically
        |
        v
  [ Glue Data Catalog ] <-- Stores table definitions and metadata
        |
        v
  [ Glue DataBrew ]     <-- Visual cleaning: nulls, types, column rename
        |
        v
  [ Amazon S3 ]         <-- Cleaned output saved to s3://bucket/cleaned/ (Parquet)
        |
        v
  [ Amazon Athena ]     <-- SQL queries on cleaned data
        |
        v
  [ Tableau Desktop ]   <-- Connect via Athena JDBC, build dashboards
```

---

## Prerequisites

- AWS account (Free Tier is sufficient)
- Tableau Desktop installed (free trial at tableau.com)
- A retail sales dataset in CSV format (download from Kaggle)
- Basic knowledge of SQL

---

## Step-by-Step Implementation

### Step 1 — Download a Retail Sales Dataset

Downloaded a free retail sales CSV dataset from Kaggle. The dataset contains the following columns:

```
order_id, order_date, customer_id, product_name, category,
quantity, unit_price, total_price, region, payment_method
```

No API or code needed — just a plain CSV file downloaded to the local machine.

---

### Step 2 — Set Up the Amazon S3 Bucket

1. Open AWS Console → S3 → Create Bucket
2. Bucket name: `retail-sales-pipeline-yourname`
3. Region: `us-east-1`
4. Block all public access: Enabled

Folder structure inside the bucket:

```
retail-sales-pipeline-yourname/
├── raw/
│   └── retail_sales.csv
└── cleaned/
    └── (DataBrew output)
```

Upload the CSV by clicking Upload inside the raw/ folder.

---

### Step 3 — Run the AWS Glue Crawler

1. AWS Glue → Crawlers → Create Crawler
2. Crawler name: `retail-raw-crawler`
3. Data source: S3 path → `s3://retail-sales-pipeline-yourname/raw/`
4. IAM Role: Create new → `AWSGlueServiceRole-retail`
5. Output database: Create new → `retail_db`
6. Finish → Run Crawler

After 1–2 minutes, verify the table `retail_sales` appears in Data Catalog with all columns.

---

### Step 4 — Profile and Clean Data with AWS Glue DataBrew

**Create Dataset:**
1. DataBrew → Datasets → Create Dataset
2. Connect to: `s3://retail-sales-pipeline-yourname/raw/retail_sales.csv`
3. File type: CSV, First row as header: Yes

**Create Project and run Profile Job first to understand the data.**

**Cleaning Recipe steps applied:**
1. Remove rows with null `order_id` or `total_price`
2. Change `order_date` to Date type (YYYY-MM-DD)
3. Cast `unit_price` and `total_price` to decimal
4. Trim whitespace from `category` and `region`
5. Standardize `category` values to lowercase
6. Rename `payment_method` to `payment_type`
7. Remove duplicate rows based on `order_id`

**Run Cleaning Job:**
- Output: `s3://retail-sales-pipeline-yourname/cleaned/`
- Output format: Parquet

---

### Step 5 — Run Second Crawler on Cleaned Data

1. Create crawler: `retail-cleaned-crawler`
2. Data source: `s3://retail-sales-pipeline-yourname/cleaned/`
3. Output database: `retail_db`
4. Run Crawler

A new table `cleaned` appears in `retail_db`.

---

### Step 6 — Query the Data with Amazon Athena

Set query result location: `s3://retail-sales-pipeline-yourname/athena-results/`

```sql
-- Total revenue by category
SELECT category,
       ROUND(SUM(total_price), 2) AS total_revenue,
       COUNT(*) AS total_orders
FROM cleaned
GROUP BY category
ORDER BY total_revenue DESC;

-- Top 10 products by quantity sold
SELECT product_name,
       SUM(quantity) AS total_units_sold
FROM cleaned
GROUP BY product_name
ORDER BY total_units_sold DESC
LIMIT 10;

-- Monthly revenue trend
SELECT SUBSTR(order_date, 1, 7) AS month,
       ROUND(SUM(total_price), 2) AS monthly_revenue
FROM cleaned
GROUP BY SUBSTR(order_date, 1, 7)
ORDER BY month;
```

---

### Step 7 — Connect Athena to Tableau

1. Download Simba Athena JDBC driver from AWS documentation
2. Tableau Desktop → Connect → Amazon Athena
3. Server: `athena.us-east-1.amazonaws.com`, Port: `443`
4. S3 Staging: `s3://retail-sales-pipeline-yourname/athena-results/`
5. Enter IAM Access Key and Secret Key
6. Select database `retail_db` → drag `cleaned` table

**Dashboards built:**
- Bar chart: Revenue by category
- Line chart: Monthly revenue trend
- Map: Revenue by region
- KPI cards: Total orders, total revenue, top category

---

## AWS Services and Cost

| Service | Free Tier | Usage | Cost |
|---|---|---|---|
| Amazon S3 | 5 GB | < 50 MB | $0.00 |
| Glue Crawler | 1 DPU-hr/month | < 0.2 DPU-hr | $0.00 |
| Glue DataBrew | 40 sessions/month | ~5 sessions | $0.00 |
| Amazon Athena | 5 GB scanned | < 100 MB | $0.00 |

**Total: $0.00**

---

## Key Learnings

- How to design an S3 data lake with raw and cleaned zone separation
- How Glue Crawler auto-detects CSV and Parquet schemas without writing code
- How DataBrew enables visual, code-free data profiling and cleaning via Recipes
- How Athena runs serverless SQL on Parquet files with no infrastructure to manage
- How to connect Tableau to a cloud query engine using JDBC

---

## Author

**Eshan Dharmendra Deo**
B.Tech Computer Science and Engineering (AI-ML)
[JSPM UNIVERSITY PUNE]
