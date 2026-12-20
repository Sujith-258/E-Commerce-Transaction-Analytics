# E-Commerce Transaction Analytics
### Sales Performance, Customer Segmentation & Purchasing Trends Using Python EDA

**Author:** Sujith D

## Project Overview

This project explores e-commerce transaction data using Python and Exploratory Data Analysis (EDA).

The goal is to understand sales performance, identify best-selling products, analyze customer purchasing behaviour, and segment customers using the RFM (Recency, Frequency, Monetary) model.

## Objectives

- Analyze overall sales performance and revenue trends.
- Identify top-selling and revenue-generating products.
- Understand country-wise sales performance.
- Analyze monthly, weekly, and hourly purchasing trends.
- Identify repeat and one-time customers.
- Segment customers using RFM analysis.
- Generate actionable business insights.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Excel

## Dataset

**Dataset:** Online Retail II

**Source:** UCI Machine Learning Repository  
https://archive.ics.uci.edu/dataset/502/online+retail+ii

The dataset contains online retail transactions from December 2009 to December 2011.

Download the Excel dataset and place `online_retail_II.xlsx` inside the `dataset/` folder.

## Project Structure

```text
E-Commerce-Transaction-Analytics/
│
├── dataset/
│   └── online_retail_II.xlsx
│
├── notebooks/
│   └── 01_dataset_understanding.ipynb
│
├── reports/
│   └── EDA_Business_Insights.md
│
├── visualization/
│   └── Saved analysis charts
│
├── .gitignore
├── requirements.txt
└── README.md
```

## Analysis Performed

1. Dataset loading and understanding
2. Data cleaning and preprocessing
3. Missing value and duplicate analysis
4. Sales and revenue analysis
5. Monthly sales trend analysis
6. Product performance analysis
7. Country-wise revenue analysis
8. Customer purchasing behaviour
9. RFM customer segmentation
10. Weekday and hourly purchasing trends
11. Repeat customer analysis
12. Business insights and recommendations


## Project Visualizations

### Monthly Sales Revenue Trend
![Monthly Revenue](visualization/monthly_sales_revenue_trend.png)

### Top 10 Best-Selling Products
![Best Selling Products](visualization/top_10_best_selling_products.png)

### Top 10 Revenue-Generating Products
![Top Revenue Products](visualization/top_10_revenue_generating_products.png)

### Customer Segmentation
![Customer Segmentation](visualization/customer_segmentation_distribution.png)

### Revenue by Weekday
![Weekday Revenue](visualization/revenue_by_weekday.png)

### Revenue by Hour
![Hourly Revenue](visualization/revenue_by_hour.png)


## Key Findings

- Total filtered sales revenue: **£20.48 million**
- Total orders: **40,077**
- Identifiable customers in RFM analysis: **5,862**
- Repeat customer rate: **72.26%**
- Champions contributed approximately **67.97%** of identifiable customer revenue.
- November 2011 recorded the highest monthly revenue.
- Thursday recorded the highest weekday revenue.
- 12 PM recorded the highest hourly revenue.

## Business Insights

- Champions are an important customer segment and should receive customer retention incentives.
- At-risk customers can be targeted with personalized offers.
- Product performance analysis can help improve inventory planning.
- Monthly and hourly trends can support marketing campaign scheduling.

## How to Run the Project

Clone the repository:

```bash
git clone https://github.com/Sujith-258/E-Commerce-Transaction-Analytics.git
cd E-Commerce-Transaction-Analytics
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Download the dataset and place it inside the `dataset/` folder.

Open the notebook:

```bash
jupyter notebook
```

Run `notebooks/01_dataset_understanding.ipynb`.

## Author

**Sujith D**

GitHub: https://github.com/Sujith-258

---

*This project was developed for practical learning and portfolio demonstration using Python and Exploratory Data Analysis.*