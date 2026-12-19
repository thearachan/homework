# 📱 Phone Accessories Sales Analysis

## 1. Project Title

**Phone Accessories Sales Analysis: Understanding Customer Purchasing Behavior and Product Sales Performance**

This project focuses on analyzing sales data from a phone accessories business in Cambodia. The main purpose is to understand customer purchasing behavior, identify the best-selling products, and compare sales performance across different product categories.

The analysis focuses on three main product categories:

- Phone Cases
- Chargers
- Earphones

By analyzing sales information, the project aims to provide useful insights that can help a business improve inventory management, understand customer demand, and make better business decisions.

---

## 2. Demo Link

- **GitHub Repository:** https://github.com/Kelra420/Phone-Accessories-Sales-Analysis
- **Project Demo:** Not available yet.

---

## 3. Table of Contents

1. Project Title
2. Demo Link
3. Table of Contents
4. Business Understanding
5. Data Understanding
6. Screenshots of Visualizations/Results
7. Technologies
8. Setup
9. Approach
10. Status
11. Credits

---

## 4. Business Understanding

### 4.1 Business Background

Phone accessories are common products in the Cambodian market because many people use smartphones for communication, entertainment, education, and business.

A phone accessories business may sell different products, including phone cases, chargers, earphones, screen protectors, cables, and other mobile accessories.

However, understanding which products customers purchase the most is important for managing inventory and improving business performance.

This project focuses on analyzing sales information from a phone accessories business to understand customer purchasing behavior and identify popular products.

### 4.2 Business Problem

A phone accessories business sells different types of products, but it may not always be clear which products have the highest customer demand.

If the business does not understand its sales performance, it may purchase too many products that customers rarely buy or run out of popular products.

Therefore, analyzing sales data can help the business understand product demand, compare sales performance, and make better purchasing and stock management decisions.

### 4.3 Project Objectives

The main objectives of this project are:

- Identify which phone accessories customers purchase the most.
- Compare the sales performance of phone cases, chargers, and earphones.
- Analyze the quantity of products sold.
- Calculate total sales revenue by product category.
- Understand customer purchasing patterns.
- Identify products with high and low sales performance.
- Provide useful information to support business decisions.

### 4.4 Main Business Questions

This project will answer the following questions:

1. Which product category has the highest number of items sold?
2. Which products generate the highest total sales revenue?
3. Are phone cases, chargers, or earphones more popular among customers?
4. Which individual products have the highest sales?
5. Which products have lower sales performance?
6. How can sales information help the business improve stock management?

### 4.5 Expected Business Benefits

The results of this project are expected to help the business:

- Understand customer purchasing behavior.
- Identify popular products.
- Make better purchasing decisions.
- Manage product inventory more effectively.
- Reduce the risk of overstocking slow-selling products.
- Improve business planning based on sales information.

---

## 5. Data Understanding

### 5.1 Data Sources

Since actual business sales records are not available for this assignment, the project will begin with a simulated sales dataset created for educational purposes.

The sample dataset will represent a phone accessories business and contain example sales transactions.

The dataset will include information about product names, categories, prices, quantities sold, and order dates.

### 5.2 Dataset Description

The dataset will contain the following information:

| Column | Description |
|---|---|
| Order_ID | Unique identification number for each order |
| Order_Date | Date when the customer placed an order |
| Product_Name | Name of the product sold |
| Category | Product category |
| Unit_Price | Selling price of one product |
| Quantity_Sold | Number of items sold |
| Total_Sales | Total revenue from each product transaction |

### 5.3 Product Categories

The analysis will focus on three main categories:

**1. Phone Cases**
- Clear Phone Cases
- Silicone Phone Cases
- Magnetic Phone Cases
- iPhone Cases
- Samsung Phone Cases

**2. Chargers**
- USB-C Cables
- Lightning Cables
- Charging Adapters
- Fast Chargers

**3. Earphones**
- Wired Earphones
- Bluetooth Earphones
- Wireless Earbuds
- Noise-Cancelling Earphones

These products are examples for the simulated dataset and do not represent actual sales records.

### 5.4 Data Quality Investigation

Before analyzing the dataset, the data will be checked to make sure it is suitable for analysis.

The investigation will include:

- Checking for missing values.
- Identifying duplicate records.
- Checking product names and categories.
- Verifying product prices.
- Checking the quantity of products sold.
- Identifying incorrect or inconsistent information.

### 5.5 Data Preparation

After investigating the dataset, the data will be organized and prepared for analysis.

The preparation process will include:

- Removing duplicate records.
- Handling missing values.
- Correcting inconsistent product categories.
- Checking numerical values.
- Calculating total sales using unit price multiplied by quantity sold.
- Organizing the data into suitable categories.

---

## 6. Screenshots of Visualizations/Results

This section will present charts and visualizations created during the data analysis process.

The visualizations will help explain sales performance and make it easier to compare different product categories.

### 6.1 Sales by Product Category

A bar chart will be used to compare the number of products sold across phone cases, chargers, and earphones.

### 6.2 Total Sales Revenue by Category

A chart will display the total revenue generated by each product category.

### 6.3 Best-Selling Products

A chart will identify the individual products with the highest quantities sold.

### 6.4 Product Sales Comparison

Visual comparisons will help identify products with higher and lower sales performance.

**Note:** Actual screenshots and analysis results will be added after completing the data analysis.

---

## 7. Technologies

The following tools and technologies are planned for this project:

| Technology | Purpose |
|---|---|
| Python | Main programming language for data analysis |
| Pandas | Data cleaning, organization, and analysis |
| Matplotlib | Creating charts and visualizations |
| Microsoft Excel | Viewing and organizing sales data |
| Jupyter Notebook | Writing and running Python analysis |
| GitHub | Storing and sharing the project |
| Markdown | Writing project documentation |

---

## 8. Setup

### 8.1 Requirements

To work with this project, the following tools are recommended:

- Python 3
- Jupyter Notebook
- Microsoft Excel or Google Sheets
- GitHub account

### 8.2 Installation

**Step 1: Install Python**

Download Python from:

https://www.python.org/downloads/

**Step 2: Install the required libraries**

Open your terminal or command prompt and run:

```bash
pip install pandas matplotlib jupyter
```

**Step 3: Clone the GitHub repository**

```bash
git clone https://github.com/Kelra420/Phone-Accessories-Sales-Analysis.git
```

**Step 4: Open the project folder**

```bash
cd Phone-Accessories-Sales-Analysis
```

**Step 5: Start Jupyter Notebook**

```bash
jupyter notebook
```

After the dataset and analysis notebook have been created, they can be opened and used to perform the analysis.

---

## 9. Approach

This project follows the Data Analysis Lifecycle, which consists of six main stages.

### 9.1 Asking the Question

The first step is to identify the main business question.

**Main Question:**

Which products do customers buy the most: phone cases, chargers, or earphones?

The purpose is to understand customer demand and identify the best-selling product categories.

### 9.2 Getting the Data

The second step is collecting the information needed for the analysis.

The project will use a simulated sales dataset containing:

- Daily sales records.
- Customer orders.
- Product names.
- Product categories.
- Product prices.
- Quantities sold.

This information will be used to understand product sales performance.

### 9.3 Investigating the Data

The third step is checking the collected data to make sure it is correct and complete.

This includes checking product prices, quantities sold, missing information, duplicate records, and incorrect product categories.

### 9.4 Preparing the Data

The fourth step is organizing and cleaning the dataset before analysis.

The process includes:

- Removing duplicate records.
- Handling missing information.
- Correcting data errors.
- Organizing products by category.
- Preparing the data for calculations and visualization.

### 9.5 Analyzing the Data

The fifth step is analyzing the prepared dataset to find useful information.

The analysis will focus on:

- Total quantity sold by product category.
- Total sales revenue.
- Best-selling products.
- Sales comparisons between product categories.
- Products with lower sales performance.

Python and Pandas will be used to organize and calculate the results.

### 9.6 Presenting the Data

The final step is presenting the results through charts, graphs, and explanations.

Matplotlib will be used to create visualizations that make the findings easier to understand.

The results will help explain which products customers purchase the most and how the business can improve its purchasing and inventory decisions.

---

## 10. Status

**Current Status: In Progress**

The project documentation and analysis plan are being prepared.

The next stages will include:

- Creating the sample sales dataset.
- Investigating and cleaning the data.
- Performing sales analysis.
- Creating charts and visualizations.
- Explaining the analysis results.
- Completing the final project documentation.

The project will be updated as each stage is completed.

---

## 11. Credits

**Created by:** Chan Theara

**GitHub Username:** Kelra420

**Project Name:** Phone Accessories Sales Analysis

**Project Type:** Data Analytics Assignment

**Purpose:** Educational Project

**Main Topic:** Analyzing phone accessories sales and customer purchasing behavior.

---

*This project is created for educational purposes. The initial dataset will use simulated sales information and will be clearly identified as sample data.*
