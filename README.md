# Superset Retail Sales Analytics and Forecasting

## Overview

This project performs **end-to-end data analysis and forecasting** on a retail sales dataset from a global superstore. The objective is to extract meaningful business insights from historical sales data and build a **time-series forecasting model** to predict future sales.

The project demonstrates the complete analytics workflow including **data cleaning, exploratory data analysis (EDA), time-series preparation, forecasting, and business intelligence dashboard development**.

---

## Dataset

The dataset contains **4 years of retail sales transactions** from a global superstore. It includes customer information, product details, order dates, shipping information, and sales values.

### Main Features

* Order ID
* Order Date
* Ship Date
* Customer ID
* Customer Name
* Segment
* Region
* Category
* Sub-Category
* Product Name
* Sales

---

## Project Workflow

### 1. Data Cleaning and Preparation

* Converted date columns into proper datetime format
* Handled missing values
* Removed duplicates
* Created additional time-based features (year, month, day)

### 2. Exploratory Data Analysis (EDA)

Performed exploratory analysis to understand sales patterns and customer behavior.

Key analyses included:

* Sales distribution
* Sales by category
* Sales by region
* Customer segment analysis
* Top products by revenue
* Monthly sales trends
* Customer purchase frequency
* Geographic sales analysis

### 3. Time Series Preparation

Prepared the dataset for time-series forecasting by:

* Aggregating sales on a daily basis
* Resampling the dataset to ensure continuous time intervals
* Applying rolling averages to observe trends
* Checking stationarity and applying differencing where necessary

### 4. Sales Forecasting

Implemented a **time-series forecasting model using Facebook Prophet** to predict future sales trends.

Steps included:

* Preparing dataset in Prophet format (`ds`, `y`)
* Training the forecasting model
* Generating future dates
* Predicting sales for the next 7 days
* Visualizing forecast results and trend components

### 5. Business Intelligence Dashboard

Developed an **interactive Power BI dashboard** to visualize business insights.

The dashboard includes:

* Total Sales KPI
* Monthly Sales Trend
* Sales by Category
* Regional Sales Distribution
* Top 10 Products by Sales
* Customer Segment Breakdown
* Interactive filters for dynamic analysis

---

## Tools and Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Prophet (Time-Series Forecasting)
* Jupyter Notebook
* Power BI
* Git & GitHub

---

## Dashboard Preview

![Dashboard Preview](Images/dashboard_preview.png)

---

## Key Insights

* The **Technology category** generated the highest sales revenue.
* The **Consumer segment** accounted for the majority of purchases.
* Sales exhibited **seasonal patterns with noticeable spikes during certain periods**.
* A small number of products contributed significantly to overall revenue.
* Regional analysis showed varying sales performance across different states.

---

## Project Structure

```
retail-sales-analytics
│
├── data
│   └── train.csv
│
├── notebooks
│   └── retail_sales_analysis.ipynb
│
├── dashboard
│   └── retail_sales_dashboard.pdf
│
├── images
│   └── dashboard_preview.png
│
└── README.md
```

---

## How to Run the Project

1. Clone the repository

```
git clone https://github.com/VamshiRealm/superstore-sales-analytics.git
```

2. Navigate to the project directory

```
cd retail-sales-analytics
```

3. Open the Jupyter Notebook

```
jupyter lab
```

4. Run the notebook to reproduce the analysis and forecasting results.

---

## Future Improvements

* Implement advanced forecasting models such as ARIMA or LSTM
* Deploy an interactive web dashboard
* Integrate real-time sales data
* Automate data pipelines for continuous analysis

---

## Author

**Vamshi Doddi**

This project was developed as part of a **data analytics portfolio to demonstrate end-to-end analytical and forecasting capabilities**.
