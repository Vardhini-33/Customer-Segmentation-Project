# Customer Segmentation Project

## Overview
This project performs customer segmentation using K-Means clustering based on customer purchasing behavior and demographic information.

The goal is to identify different customer groups and analyze their spending patterns to help businesses make better marketing decisions.

---

## Features
- Customer segmentation using K-Means clustering
- Data preprocessing and analysis
- Elbow Method for optimal cluster selection
- Data visualization using Matplotlib and Seaborn
- Identification of customer spending patterns

---

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## Dataset
The dataset used in this project contains:
- Customer ID
- Gender
- Age
- Annual Income
- Spending Score

Dataset File:
`Mall_Customers.csv`

---

## Project Workflow

### 1. Data Loading
Load the dataset using Pandas.

### 2. Exploratory Data Analysis
Analyze customer income and spending behavior using visualizations.

### 3. Feature Selection
Select important features for clustering:
- Annual Income
- Spending Score

### 4. Clustering
Apply K-Means clustering algorithm.

### 5. Elbow Method
Determine the optimal number of clusters.

### 6. Visualization
Visualize customer segments and cluster centroids.

---

## Output
The project groups customers into different segments such as:
- High Income - High Spending
- High Income - Low Spending
- Low Income - High Spending
- Low Income - Low Spending

---

## Files Included

- `customer_segmentation.ipynb` → Main Jupyter Notebook
- `Mall_Customers.csv` → Dataset file

---

## How to Run

1. Install required libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```
2.Run Jupyter Notebook
```
jupyter notebook
```
3.Open:
```
customer_segmentation.ipynb
```
