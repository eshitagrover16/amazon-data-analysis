# 🛒 Amazon Data Analysis

## 📌 Project Overview

This project performs an **Exploratory Data Analysis (EDA)** on an Amazon product dataset using **Python, Pandas, and Matplotlib**.

The objective is to analyze Amazon products based on **categories, pricing, discounts, ratings, and customer reviews**, and generate insights through data cleaning, transformation, analysis, and visualization.

---

## 📂 Dataset

- **Dataset:** Amazon Product Dataset
- **Format:** CSV
- **Rows:** 1,465
- **Columns:** 16
- **Main Features:** Product Name, Category, Discounted Price, Actual Price, Discount Percentage, Rating, Rating Count, Reviews, Product Links

The dataset contains product information, pricing details, customer ratings, review information, and product links. :contentReference[oaicite:1]{index=1}

---

## 🎯 Project Objectives

- Analyze the distribution of products across categories.
- Identify the top 10 product categories.
- Analyze average discount percentages by category.
- Identify highly rated products.
- Analyze products based on rating count.
- Examine the relationship between discount percentage and product rating.
- Analyze product pricing and customer ratings.
- Generate insights from Amazon product data.

---

## 🛠️ Technologies Used

- Python
- Pandas
- Matplotlib
- Google Colab

---

## 📊 Project Workflow

### 1. Data Loading

- Imported the dataset using Pandas.
- Loaded the Amazon CSV dataset from Google Drive.
- Examined the first few records of the dataset.

### 2. Data Exploration

- Examined the shape and structure of the dataset.
- Dataset contains **1,465 records and 16 columns**.
- Checked data types using `info()`.
- Examined descriptive statistics using `describe()`.
- Checked for missing values.

### 3. Data Cleaning

- Identified missing values in the dataset.
- Found 2 missing values in the `rating_count` column.
- Removed records with missing `rating_count` values.
- Converted discount percentage and rating values into numeric format where required.
- Split multi-level product categories using `|`.
- Used `explode()` to perform category-level analysis. :contentReference[oaicite:2]{index=2} :contentReference[oaicite:3]{index=3}

### 4. Exploratory Data Analysis (EDA)

- Top 10 Product Categories
- Average Discount Percentage by Category
- Top Rated Products
- Products with High Rating Counts
- Discount Percentage vs Product Rating
- Product Pricing and Rating Analysis

---

## 📈 Key Findings

- The dataset contains **1,465 Amazon product records across 16 columns**. :contentReference[oaicite:4]{index=4}
- **Electronics** is the most frequently occurring top-level category with 526 products.
- **Computers & Accessories** and **Home & Kitchen** are also among the most represented categories. :contentReference[oaicite:5]{index=5}
- The most common discounted price in the dataset is **₹199**.
- The most common actual price is **₹999**.
- The most common discount percentage is **50%**.
- The most common rating is **4.1**. :contentReference[oaicite:6]{index=6}
- Some categories show very high average discount percentages, including Earpads, Cable Connection Protectors, and Phone Charms, each reaching an average of **90%** in the notebook's category-level analysis. :contentReference[oaicite:7]{index=7}
- Among products with at least 1,000 reviews and ratings of at least 4.5, the highest-rated products reach **4.8**. :contentReference[oaicite:8]{index=8}

---

## 💡 Skills Demonstrated

- Data Loading
- Data Exploration
- Data Cleaning
- Missing Value Handling
- Data Transformation
- Feature Engineering
- Exploratory Data Analysis (EDA)
- Data Visualization
- Category Analysis
- Pricing Analysis
- Rating Analysis
- Pandas
- Matplotlib

---

## 📁 Repository Structure

```text
amazon-data-analysis/
│
├── Amazon_data_analysis.ipynb
├── amazon.csv
├── README.md
