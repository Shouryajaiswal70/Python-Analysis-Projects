
# 🍔 Swiggy Bangalore Outlet Data Analysis

### Exploratory Data Analysis (EDA) - A Python-Based Data Analytics Project

An Exploratory Data Analysis project using **Python, Pandas and NumPy** to analyse Swiggy restaurant outlet data in Bangalore. The project explores restaurant distribution, customer ratings, pricing patterns and affordable restaurant options through data cleaning, analysis and visualization.

---

## 📌 Project Overview

This project focuses on analysing restaurant outlet data from Swiggy across different locations in Bangalore.

The main objective is to understand the distribution of restaurants, compare their ratings and approximate costs, and identify affordable restaurant options using Python libraries.

The project involves data cleaning, data manipulation, exploratory analysis and visualization to extract meaningful observations from the dataset.

## ✨ Key Objectives

- Analyse the number of restaurant outlets across different locations.
- Explore restaurant rating patterns.
- Compare restaurant ratings and cost for two across locations.
- Identify affordable restaurant options.
- Examine the relationship between restaurant ratings and pricing.

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly

---

## 📊 Dataset Information

The dataset contains **118 records and 5 columns**.

| Column | Description |
|:---|:---|
| Shop_Name | Name of the restaurant |
| Cuisine | Type of cuisine offered |
| Location | Restaurant location |
| Rating | Customer rating |
| Cost_for_Two | Approximate cost for two people |

---

## 🐍 Python Code Overview

### 1. Importing Libraries

Pandas and NumPy are used for data manipulation and numerical operations, while Matplotlib, Seaborn and Plotly are used for visualization.

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
import plotly.express as px
```

### 2. Data Loading and Exploration

The dataset is loaded into a Pandas DataFrame to understand its structure, columns, data types and initial records.

```python
swiggy.head()

swiggy.shape

swiggy.info()

swiggy.describe()
```

### 3. Data Cleaning and Preprocessing

Missing rating values represented by `--` are handled as missing numerical values. The rating column is converted into a numeric format.

```python
swiggy['Rating'] = pd.to_numeric(
    swiggy['Rating'].replace('--', np.nan)
)
```

The ₹ symbol is removed from the cost column, and the values are converted into integers for numerical analysis.

```python
swiggy['Cost_for_Two'] = (
    swiggy['Cost_for_Two']
    .str.replace('₹', '')
    .astype(int)
)
```

### 4. Location-Wise Outlet Analysis

The `value_counts()` function is used to examine the number of restaurant records associated with different locations.

```python
swiggy['Location'].value_counts()
```

The dataset is also filtered to analyse major areas such as Koramangala, BTM and HSR.

```python
swiggy_Koramangala = swiggy[
    swiggy['Location'].str.contains(
        'Koramangala', case=False, na=False
    )
]
```

### 5. Rating and Cost Analysis

Filtering and descriptive statistics help explore restaurant ratings and pricing patterns.

```python
swiggy_Koramangala[
    ['Rating', 'Cost_for_Two']
].describe()
```

Similar analysis is performed for BTM and HSR to compare the selected locations.

### 6. Identifying Affordable Restaurants

Restaurants are filtered and sorted according to their cost for two to identify affordable options.

```python
affordable = swiggy[
    swiggy['Cost_for_Two'] <= 250
]

affordable.sort_values(
    by='Cost_for_Two',
    ascending=True
)
```

### 7. Interactive Data Visualization

Plotly is used to create an interactive scatter plot to explore the relationship between restaurant ratings and cost.

```python
px.scatter(
    restaurant,
    x='Rating',
    y='Cost_for_Two',
    color='Rating',
    size='Cost_for_Two'
)
```

Each point represents a restaurant, helping visualize how ratings and pricing vary across the selected restaurants.

---

## 📈 Analysis & Visualizations

The project includes:

- Rating distribution histograms for Koramangala, BTM and HSR.
- Cost-for-two distribution histograms for the three selected areas.
- Location-wise restaurant analysis.
- Affordable restaurant identification.
- Interactive scatter plot comparing ratings and pricing.

## 📚 Key Concepts Learned

- Data Loading and Exploration
- Data Cleaning and Preprocessing
- Handling Missing Values
- Pandas DataFrame Operations
- Data Filtering and Sorting
- GroupBy and Aggregation
- Descriptive Statistics
- Data Visualization
- Exploratory Data Analysis (EDA)

---

## 🚀 How to Run

1. Install Python and Jupyter Notebook.
2. Download or clone this repository.
3. Install the required Python libraries.
4. Open `SwiggyDataAnalysis.ipynb` in Jupyter Notebook.
5. Keep the CSV dataset in the same project folder.
6. Run the notebook cells sequentially.

## 🎯 Learning Purpose

This project was developed to gain practical experience in Exploratory Data Analysis using Python. It helped strengthen my understanding of Pandas, NumPy, data cleaning, data manipulation, statistical exploration and visualization.

It also provided hands-on experience in analysing real-world-style business data and interpreting patterns through visual representations.

---

## 📂 Project Source Code

The code snippets above provide a brief overview of the Python concepts and analytical techniques used in this project.

**For the complete analysis and original implementation, open:**

`SwiggyDataAnalysis.ipynb`

---

## 📂 Project Files

| File | Description |
|---|---|
| `SwiggyDataAnalysis.ipynb` | Complete Python analysis and visualizations. |
| `SwiggyDataAnalysis.html` | Browser-friendly version of the notebook. |
| `Swiggy Bangalore Outlet Details.csv` | Dataset used for the analysis. |
| `requirements.txt` | Required Python libraries. |
| `README.md` | Project overview and documentation. |

### Folder Structure

```text
Swiggy-Outlet-Data-Analysis/
├── README.md
├── SwiggyDataAnalysis.ipynb
├── SwiggyDataAnalysis.html
├── Swiggy Bangalore Outlet Details.csv
└── requirements.txt
```

---

**Project Type:** Exploratory Data Analysis (EDA)  
**Domain:** Food & Restaurant Industry  
**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Plotly

**Created as a Data Analytics practice project.**
