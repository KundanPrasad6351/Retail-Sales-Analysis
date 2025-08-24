# 🛍️ SQL Retail Sales Analysis (Project 1)

## 📌 Project Overview
**Title**: Retail Sales Analysis  
**Level**: Beginner – Intermediate  
**Database**: `sql_project1`  

This project demonstrates **SQL for data cleaning, exploration, and business analysis** using a retail sales dataset.  
It covers database setup, data cleaning, exploratory data analysis (EDA), and answering **10 business questions** with SQL queries.  

---

## 🎯 Objectives
1. **Database Setup** – Create and configure a retail sales database.  
2. **Data Cleaning** – Identify and remove missing or invalid records.  
3. **Data Exploration (EDA)** – Understand the dataset (customers, categories, transactions).  
4. **Business Analysis** – Solve real-world problems with SQL queries.  

---

## 🗂️ Database Setup  

We first create a **database** (`sql_project1`) and a **table** (`retail_sales`) to store the sales records.  

```sql
-- Create the database
CREATE DATABASE sql_project1;
USE sql_project1;

-- Create the main table to store retail transactions
CREATE TABLE retail_sales 
(
    transaction_id INT PRIMARY KEY,	 -- Unique transaction identifier
    sale_date DATE,	                 -- Date of the sale
    sale_time TIME,	                 -- Time of the sale
    customer_id INT,                 -- Unique ID for each customer
    gender VARCHAR(15),              -- Gender of the customer
    age INT,                         -- Age of the customer
    category VARCHAR(15),	         -- Product category (Clothing, Beauty, etc.)
    quantity INT,                    -- Number of items purchased
    price_per_unit FLOAT,	         -- Price of one unit
    cogs FLOAT,                      -- Cost of goods sold
    total_sale FLOAT                 -- Total sale value for the transaction
);

```

---

## 🧹 Data Cleaning & Exploration  
### Before analysis, we must check for null values and remove invalid rows.
### Null Checks  
```sql
-- Check if there are any null values in critical columns
SELECT * FROM retail_sales
WHERE transaction_id IS NULL 
   OR sale_date IS NULL 
   OR sale_time IS NULL
   OR gender IS NULL
   OR category IS NULL
   OR quantity IS NULL
   OR cogs IS NULL
   OR total_sale IS NULL;
```

### Remove Invalid Records  
```sql
-- Disable safe mode for deletion
SET SQL_SAFE_UPDATES = 0;

-- Delete rows where any essential field is missing
DELETE FROM retail_sales
WHERE 
    (transaction_id IS NULL
    OR sale_date IS NULL
    OR sale_time IS NULL
    OR gender IS NULL
    OR category IS NULL
    OR quantity IS NULL
    OR cogs IS NULL
    OR total_sale IS NULL)
    AND transaction_id IS NOT NULL;
```

### Exploration Queries  
```sql
-- Find total number of transactions in the dataset
SELECT COUNT(*) FROM retail_sales;

-- Count of unique customers in the dataset
SELECT COUNT(DISTINCT customer_id) FROM retail_sales;

-- List of unique product categories available
SELECT DISTINCT category FROM retail_sales;
```

---

## 📊 Business Analysis Queries (Business Questions & SQL Queries)

### Q1. Retrieve all sales made on a specific date `2022-11-05`
```sql
SELECT * FROM retail_sales 
WHERE sale_date = '2022-11-05';
```

### Q2. Find all Clothing sales in November 2022 where the quantity sold was at least 4 (quantity ≥ 4)
```sql
SELECT * FROM retail_sales
WHERE category ='Clothing' 
  AND quantity >= 4 
  AND sale_date BETWEEN '2022-11-01' AND '2022-11-30';
```

### Q3. Calculate the total sales amount and total number of orders for each product category
```sql
SELECT category, SUM(total_sale) AS sale_amount, COUNT(*) AS total_orders
FROM retail_sales
GROUP BY category;
```

### Q4. Find the average age of customers who purchased items from the Beauty category
```sql
SELECT ROUND(AVG(age),2) AS avg_age
FROM retail_sales
WHERE category = 'Beauty';
```

### Q5. Retrieve all transactions with sales greater than 1000 (total_sale > 1000)
```sql
SELECT * FROM retail_sales
WHERE total_sale > 1000;
```

### Q6. Count the number of transactions by each gender within each product category
```sql
SELECT gender, category, COUNT(transaction_id) AS total_transactions
FROM retail_sales
GROUP BY gender, category
ORDER BY category;
```

### Q7. Calculate the average sales per month and identify the best-selling month in each year
```sql
SELECT year, month, avg_sale 
FROM (
    SELECT 
        YEAR(sale_date) AS year,
        MONTH(sale_date) AS month, 
        ROUND(AVG(total_sale),2) AS avg_sale,
        RANK() OVER (
            PARTITION BY YEAR(sale_date) 
            ORDER BY AVG(total_sale) DESC
        ) AS rnk
    FROM retail_sales
    GROUP BY YEAR(sale_date), MONTH(sale_date)
) AS monthly_sale
WHERE rnk = 1;
```

### Q8. Identify the top 5 customers based on the highest total sales
```sql
SELECT customer_id, SUM(total_sale) AS sale_amount
FROM retail_sales
GROUP BY customer_id
ORDER BY sale_amount DESC
LIMIT 5;
```

### Q9. Find the number of unique customers who purchased items from each product category (Unique customers per category)
```sql
SELECT category, COUNT(DISTINCT customer_id) AS uniq_customers
FROM retail_sales
GROUP BY category;
```

### Q10. Classify sales into Morning, Afternoon, and Evening shifts and count the number of orders in each shift [Orders by shift (Morning, Afternoon, Evening)]
```sql
SELECT 
    CASE 
        WHEN HOUR(sale_time) < 12 THEN 'Morning'
        WHEN HOUR(sale_time) BETWEEN 12 AND 17 THEN 'Afternoon'
        ELSE 'Evening'
    END AS shift,
    COUNT(*) AS total_orders
FROM retail_sales
GROUP BY shift
ORDER BY total_orders DESC;
```

---

## 📌 Key Findings  

- **Customer Demographics** – Clothing and Beauty are top categories.  
- **High-Value Transactions** – Multiple orders exceeded 1000 in value.  
- **Trends** – Best-selling months vary by year, highlighting seasonality.  
- **Top Customers** – A small group drives significant revenue.  
- **Shift Insights** – Most sales happen in **Afternoon and Evening**.  

---

## 📝 Conclusion  

This project demonstrates the end-to-end process of data analysis with SQL, starting from database creation and cleaning, to exploratory data analysis and solving real business problems.  

- Database setup & cleaning  
- Exploratory data analysis (EDA)  
- Business problem-solving with SQL  

Such analysis helps businesses understand **sales patterns, customer behavior, and category performance**, enabling **data-driven decisions**.   

---

## 👨‍💻 Author – *KUNDAN PRASAD*  

This project is part of my **portfolio**, showcasing SQL for data analysis.  
  
- 💼 [LinkedIn](https://www.linkedin.com/in/kundanprasad26/) – Professional networking  

---
