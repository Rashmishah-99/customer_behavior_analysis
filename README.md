# 📊 Customer Shopping Behaviour Analysis

## 📌 Overview
An analysis of 3,900 customer records using Python, PostgreSQL and Power BI.

## 🛠 Tools
Python (pandas), Jupyter Notebook, PostgreSQL, Power BI

## 🚀 Workflow
1. Loaded the CSV and checked data types, summary statistics and missing values
2. Filled 37 missing review ratings with category medians
3. Standardised column names and removed a duplicate column
4. Created age group and purchase frequency columns
5. Loaded the cleaned data into PostgreSQL
6. Built an interactive Power BI dashboard with KPIs, charts and slicers

## 📈 Key Insights
- Total purchases: $233,081 (average $59.76)
- Clothing and Accessories made up about 77% of purchase value
- 73% of customers were not subscribers
- Young Adults had the highest purchase value among age groups

## 📊 Dashboard Preview
![Dashboard](dashboard.png)

## ▶️ How to Run
1. Clone this repository
2. Install the packages: `pip install pandas numpy sqlalchemy psycopg2-binary`
3. Create a PostgreSQL database named `customer_behavior`
4. Run all cells in the notebook
5. Open the `.pbix` file in Power BI Desktop and update the data source if needed
