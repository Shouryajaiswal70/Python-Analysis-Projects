# 🛍️ Retail Sales Data Analysis

### Exploratory Data Analysis (EDA) - A Python-Based Data Analytics Project

An Exploratory Data Analysis project using **Python and its libraries** to analyse retail transaction data. The project explores sales revenue, monthly and daily sales patterns, country-wise performance, top-selling products and customer purchasing activity through data cleaning, analysis and visualization.

---

## 📌 Project Overview

This project focuses on analysing retail transaction data to understand sales performance and customer activity across different countries.

The main objective is to explore revenue patterns, identify high-performing months and days, examine country-wise sales, and analyse product and customer contributions to overall revenue.

The project involves data cleaning, data manipulation, feature engineering, exploratory analysis and visualization to extract meaningful observations from the dataset.

## ✨ Key Objectives

- Clean and preprocess the retail transaction dataset.
- Analyse overall revenue generated from retail transactions.
- Explore monthly and day-wise sales patterns.
- Identify countries contributing the highest revenue.
- Identify the top-performing products based on revenue.
- Analyse customer-wise revenue contributions.
- Examine customer transaction frequency.

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

---

## 📊 Dataset Information

The original dataset contains **541,909 records and 8 columns**.

| Column | Description |
|:---|:---|
| InvoiceNo | Unique invoice number associated with a transaction. |
| StockCode | Product code used to identify an item. |
| Description | Description or name of the product. |
| Quantity | Number of units purchased in a transaction. |
| InvoiceDate | Date and time of the transaction. |
| UnitPrice | Price per unit of the product. |
| CustomerID | Unique identifier assigned to a customer. |
| Country | Country associated with the transaction. |

**Dataset Period:** December 2010 – December 2011

After removing records with missing CustomerID values, duplicate records and cancelled invoices, **392,732 records** remain for analysis.

---

## 🐍 Python Code Overview

### 1. Importing Libraries

Pandas and NumPy are used for data manipulation and numerical operations, while Matplotlib and Seaborn are used for data visualization.

~~~python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
~~~

### 2. Data Loading and Exploration

The dataset is loaded into a Pandas DataFrame using `read_csv()`. Initial exploration helps understand its structure, dimensions, columns, data types and statistical summary.

~~~python
df = pd.read_csv('data.csv', encoding='latin1')

df.head()
df.shape
df.columns
df.info()
df.describe()
~~~

### 3. Data Cleaning and Preprocessing

The dataset is checked for missing values and duplicate records.

Rows with missing CustomerID values are removed because customer-level analysis is part of the project.

~~~python
df.isnull().sum()
df.duplicated().sum()

df = df.dropna(subset=['CustomerID'])
~~~

Duplicate records are removed to avoid counting repeated transaction entries.

~~~python
df = df.drop_duplicates()
~~~

Cancelled invoices are identified by the letter `C` in the InvoiceNo column and excluded from the analysis.

~~~python
df = df[~df['InvoiceNo'].str.contains('C')]
~~~

After these cleaning steps, the dataset contains **392,732 records**.

### 4. Feature Engineering

The InvoiceDate column is converted into a datetime format to extract useful time-based information.

New columns are created for month, year and day of the week.

~~~python
df['InvoiceDate'] = pd.to_datetime(df['InvoiceDate'])

df['Month'] = df['InvoiceDate'].dt.month
df['year'] = df['InvoiceDate'].dt.year
df['Day'] = df['InvoiceDate'].dt.day_name()
~~~

A new Revenue column is calculated by multiplying Quantity by UnitPrice.

~~~python
df['Revenue'] = df['Quantity'] * df['UnitPrice']
~~~

### 5. Revenue and Sales Analysis

The total revenue is calculated by adding the revenue generated from all transaction records.

~~~python
total_revenue = df["Revenue"].sum()

print("Total revenue:", total_revenue)
~~~

Monthly revenue is calculated by grouping transaction records according to the Month column.

~~~python
monthly_sales = df.groupby('Month')['Revenue'].sum()

print("Monthly Sales", monthly_sales)
~~~

The top five months are then identified based on revenue.

~~~python
monthly_sales = (
    df.groupby('Month')['Revenue']
    .sum()
    .sort_values(ascending=True)
    .tail(5)
)
~~~

Day-wise revenue is analysed to understand how sales vary across different days of the week.

~~~python
daily_sales = (
    df.groupby('Day')['Revenue']
    .sum()
    .sort_values(ascending=False)
)
~~~

### 6. Country-Wise and Product-Wise Analysis

The dataset contains transactions from multiple countries. Grouping revenue by country helps identify the highest-revenue markets.

~~~python
top_country = (
    df.groupby('Country')['Revenue']
    .sum()
    .sort_values(ascending=False)
    .head(10)
)
~~~

Product performance is analysed by grouping revenue according to product descriptions.

~~~python
top_product = (
    df.groupby('Description')['Revenue']
    .sum()
    .sort_values(ascending=False)
    .head(10)
)
~~~

### 7. Customer Analysis

Customer-wise revenue is calculated to identify the top 20 customers based on their total revenue contribution.

~~~python
top_customer = (
    df.groupby('CustomerID')['Revenue']
    .sum()
    .sort_values(ascending=False)
    .head(20)
)
~~~

The `value_counts()` function is also used to examine the frequency of transaction records associated with each customer.

~~~python
repeated_customer = df['CustomerID'].value_counts()

print(repeated_customer)
~~~

### 8. Data Visualization

Matplotlib is used to visualize the results of the analysis through bar charts and a line chart.

**Country-Wise Revenue**

~~~python
top_country.plot(kind='bar', color='orange', zorder=2)

plt.title("Top 10 Countries")
plt.grid()
plt.show()
~~~

**Product-Wise Revenue**

~~~python
top_product.plot(kind='bar', color='pink', zorder=2)

plt.title("Top 10 Products")
plt.grid()
plt.show()
~~~

**Monthly Sales**

~~~python
monthly_sales.plot(
    kind='line',
    marker='o',
    markerfacecolor='red'
)

plt.grid()
plt.show()
~~~

**Day-Wise Revenue**

~~~python
daily_sales.plot(kind='bar', color='purple', zorder=2)

plt.grid()
plt.show()
~~~

These visualizations help compare revenue across countries, products, months and days.

---

## 📈 Analysis & Visualizations

The project includes:

- Overall retail revenue calculation.
- Monthly sales analysis.
- Top five months based on revenue.
- Day-wise revenue analysis.
- Top 10 countries based on revenue.
- Top 10 products based on revenue.
- Top 20 customers based on revenue.
- Customer transaction-record frequency analysis.
- Bar charts for country-wise, product-wise and day-wise revenue.
- A line chart for the selected monthly sales data.

## 📚 Key Concepts Learned

- Data Loading and Exploration
- Data Cleaning and Preprocessing
- Handling Missing Values
- Removing Duplicate Records
- Filtering Cancelled Transactions
- Pandas DataFrame Operations
- DateTime Conversion
- Feature Engineering
- Creating New Columns
- Revenue Calculation
- GroupBy and Aggregation
- Sorting and Filtering
- Customer-Level Analysis
- Data Visualization
- Exploratory Data Analysis (EDA)

---

## 🚀 How to Run

1. Install Python and Jupyter Notebook.
2. Download or clone this repository.
3. Install the required Python libraries.
4. Open `RetailSaleAnalysis.ipynb` in Jupyter Notebook.
5. Keep `data.csv` in the same project folder.
6. Run the notebook cells sequentially.

## 🎯 Learning Purpose

This project was developed to gain practical experience in Exploratory Data Analysis using Python.

It helped strengthen my understanding of Pandas, NumPy, data cleaning, feature engineering, date-based analysis, revenue calculations, grouping and aggregation, and data visualization.

It also provided hands-on experience in analysing retail transaction data and exploring business-related patterns through numerical analysis and visual representations.

---

## 📂 Project Source Code

The code snippets above provide a brief overview of the Python concepts and analytical techniques used in this project.

**For the complete analysis and original implementation, open:**

`RetailSaleAnalysis.ipynb`

---

## 📂 Project Files

| File | Description |
|---|---|
| `RetailSaleAnalysis.ipynb` | Complete Python analysis and visualizations. |
| `data.csv` | Retail transaction dataset used for the analysis. |
| `requirements.txt` | Required Python libraries. |
| `README.md` | Project overview and documentation. |

> **Note:** The dataset is provided in compressed GZIP format to reduce file size. Download and extract `data.csv.gz` before running the notebook.

### Folder Structure

    Retail-Sales-Analysis/
    ├── README.md
    ├── RetailSaleAnalysis.ipynb
    ├── data.csv.gz
    └── requirements.txt

---

**Project Type:** Exploratory Data Analysis (EDA)  
**Domain:** Retail & E-commerce  
**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn

**Created as a Data Analytics practice project.**
