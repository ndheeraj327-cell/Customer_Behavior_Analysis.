🛒 Customer Behavior Analysis

A Python-based exploratory data analysis project focused on understanding e-commerce customer behavior through purchasing patterns, customer demographics, payment methods, returns, churn, product categories, and purchase trends.

📌 Project Overview

This project analyzes an e-commerce customer dataset containing 250,000 records and 13 columns. The analysis uses Python data-analysis and visualization libraries to explore customer purchasing behavior and identify useful business patterns.

The project includes visual analysis of:

Product category distribution

Customer age and purchase amount

Payment method usage

Gender distribution

Customer churn

Returns

Purchase activity over time

Product price distribution

Relationships between price, quantity, purchase amount, and age

The source project also imports Scikit-learn components for K-Means clustering, PCA, scaling, and silhouette analysis, along with PySpark components for distributed processing. The supplied report, however, primarily demonstrates exploratory analysis and visualization rather than a completed clustering workflow.

🧰 Technologies Used

Technology

Purpose

Python

Core programming language

NumPy

Numerical operations

Pandas

Data loading and data manipulation

Matplotlib

Data visualization

Seaborn

Statistical visualization

Scikit-learn

Clustering and machine-learning utilities

PySpark

Distributed data-processing components

📂 Dataset

The dataset used in the project is an e-commerce customer dataset with 250,000 rows and 13 columns.

Main Columns

Customer ID

Purchase Date

Product Category

Product Price

Quantity

Total Purchase Amount

Payment Method

Customer Age

Returns

Customer Name

Age

Gender

Churn

The report loads the data using Pandas and converts Purchase Date to a datetime field for time-based analysis.

📊 Project Preview

1. Product Category Analysis

A count plot compares the number of transactions across Electronics, Home, Clothing, and Books.

The supplied visualization shows Clothing and Books with higher transaction counts than Electronics and Home.

2. Payment Method Analysis

The project analyzes payment-method usage using both pie and bar charts.

The report's pie chart shows:

Credit Card — 40.2%

PayPal — 29.9%

Cash — 20.0%

Crypto — 9.9%

3. Customer Age vs Purchase Amount

A line plot and scatter plot examine the relationship between customer age and total purchase amount.

The line visualization in the report shows an overall upward pattern in average purchase amount across the displayed age range.

4. Gender Analysis

A bar chart compares male and female customer-record counts. The distribution is broadly balanced in the supplied dataset.

5. Churn Analysis

The project visualizes the Churn field using a count plot, allowing retained and churned customer records to be compared.

6. Returns Analysis

A count plot is used to compare records with and without returns.

7. Purchase Trend Analysis

Purchase Date is converted to datetime and used for purchase-count analysis over time.

8. Customer Age Distribution

A histogram with KDE is used to understand the distribution of customer ages.

9. Product Price Analysis

A box plot is used to examine product-price spread and potential outliers.

A violin plot further compares product-price distributions across product categories.

10. Multivariate Analysis

A pair plot examines relationships among:

Product Price

Quantity

Total Purchase Amount

Customer Age

📈 Visualizations Included

The project report demonstrates the following charts:

Bar charts

Line charts

Pie chart

Scatter plots

Histogram with KDE

Box plot

Violin plot

Time-series plot

Pair plot

🔬 Analysis Workflow

Dataset
   ↓
Load CSV with Pandas
   ↓
Inspect Customer & Purchase Data
   ↓
Convert Purchase Date to Datetime
   ↓
Explore Categorical & Numerical Variables
   ↓
Create Statistical Visualizations
   ↓
Analyze Customer Behavior
   ↓
Identify Purchasing, Return & Churn Patterns

🚀 How to Run

1. Clone the repository

git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
cd YOUR_REPOSITORY

2. Create a virtual environment

python -m venv venv

3. Activate the environment

Windows

venv\Scripts\activate

macOS / Linux

source venv/bin/activate

4. Install dependencies

pip install numpy pandas matplotlib seaborn scikit-learn pyspark

5. Update the dataset path

The supplied project reads the CSV using a local Windows path. Update the path to match your repository structure, for example:

dataset = pd.read_csv("data/ecommerce_customer_data_custom_ratios.csv")

6. Run the analysis

If the project is stored as a Python script:

python customer_behavior_analysis.py

If it is stored as a Jupyter Notebook:

jupyter notebook

💻 Core Code Example

import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

dataset = pd.read_csv("data/ecommerce_customer_data_custom_ratios.csv")

dataset["Purchase Date"] = pd.to_datetime(dataset["Purchase Date"])

plt.figure(figsize=(10, 5))
sns.countplot(x="Product Category", data=dataset)
plt.title("Product Category Distribution")
plt.xticks(rotation=45)
plt.show()

📌 Key Project Insights

Based on the supplied analysis report:

The dataset contains 250,000 customer purchase records.

Clothing and Books have the largest transaction counts among the displayed product categories.

Credit Card is the most frequently used payment method, followed by PayPal.

The report shows an increasing trend in purchase amount across customer ages in its line visualization.

Customer gender records are approximately balanced.

Churn and return behavior are explicitly analyzed as separate business dimensions.

Product price is examined using both box and violin plots.

The pair plot provides a multivariate view of product price, quantity, total purchase amount, and customer age.

📁 Suggested Repository Structure

customer-behavior-analysis/
│
├── data/
│   └── ecommerce_customer_data_custom_ratios.csv
│
├── notebooks/
│   └── customer_behavior_analysis.ipynb
│
├── src/
│   └── customer_behavior_analysis.py
│
├── images/
│   ├── product_category.png
│   ├── payment_methods.png
│   ├── customer_age_purchase.png
│   ├── churn.png
│   └── returns.png
│
├── README.md
└── requirements.txt

📦 requirements.txt

numpy
pandas
matplotlib
seaborn
scikit-learn
pyspark

🔗 GitHub

Replace the placeholders below with your actual GitHub repository URL.

Project Preview: https://github.com/YOUR_USERNAME/YOUR_REPOSITORY

Source Code: https://github.com/YOUR_USERNAME/YOUR_REPOSITORY/tree/main

GitHub Blame: https://github.com/YOUR_USERNAME/YOUR_REPOSITORY/blame/main/README.md

🎯 Future Improvements

Possible extensions for this project include:

Implementing the imported K-Means clustering workflow.

Using PCA for customer-segment visualization.

Evaluating clusters with silhouette score.

Building an RFM-based customer segmentation model.

Creating a churn-prediction model.

Adding automated data-cleaning and preprocessing.

Building an interactive dashboard using Power BI or Streamlit.

Adding automated tests and reusable analysis functions.

Creating a complete PySpark pipeline for large-scale processing.

👨‍💻 Author

Dheeraj Singh Negi

B.Tech — Computer Science Engineering

Interested in Data Analytics, Python, SQL, Excel, and Power BI.

📄 Project Source

This README is based on the supplied Customer Behavior Analysis project report. The report demonstrates the dataset structure, Python imports, exploratory analysis, and visualization workflow used in the project.
