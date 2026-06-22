# Retail Sales Forecasting and Executive Dashboard

## Project Overview

This project analyses historical retail sales data from Rossmann, one of Europe's largest pharmacy retail chains. The objective was to identify sales trends, evaluate the impact of promotions, compare store performance, and forecast future sales using time series forecasting techniques.

The project combines data analytics, business intelligence, and forecasting methods to provide actionable insights that support inventory planning, promotional strategy, and executive decision-making.

---

## Business Problem

Retail businesses rely heavily on accurate sales forecasting to optimize inventory levels, staffing requirements, and promotional campaigns.

Rossmann operates over 1,000 stores and generates millions of sales transactions annually. Management requires insights into:

* Sales performance over time
* The effectiveness of promotional campaigns
* Performance differences across store types
* Weekly sales patterns
* Future sales expectations

The objective of this project was to transform raw sales data into actionable business intelligence and develop a forecasting model capable of predicting future sales trends.

---

## Dataset

### Rossmann Store Sales Dataset


The dataset used in this project exceeds GitHub's recommended file size limits and is therefore not included in this repository.

Dataset source:
https://www.kaggle.com/competitions/rossmann-store-sales

To reproduce the analysis:

1. Download train.csv and store.csv from Kaggle.
2. Place the files in the data/ directory.
3. Run the notebook.
The dataset contains daily sales information for Rossmann stores between 2013 and 2015.

### Dataset Characteristics

| Feature            | Value       |
| ------------------ | ----------- |
| Sales Records      | 784,451     |
| Stores             | 1,115       |
| Observation Period | 2013 – 2015 |
| Variables          | 18          |
| Forecast Horizon   | 12 Months   |

### Key Variables

| Variable            | Description                    |
| ------------------- | ------------------------------ |
| Sales               | Daily sales revenue            |
| Customers           | Number of customers            |
| Promo               | Promotion indicator            |
| StoreType           | Store classification           |
| StateHoliday        | Public holiday indicator       |
| SchoolHoliday       | School holiday indicator       |
| CompetitionDistance | Distance to nearest competitor |
| Date                | Transaction date               |

---

## Tools and Technologies

### Programming

* Python
* Pandas
* NumPy

### Visualisation

* Matplotlib
* Power BI

### Forecasting

* Prophet

### Version Control

* Git
* GitHub

---

## Methodology

### Data Preparation

* Merged store information with sales records.
* Converted date fields into datetime format.
* Created additional time-based features.
* Handled missing values in competition-related variables.

### Exploratory Data Analysis

The following analyses were performed:

* Monthly sales trends
* Promotion effectiveness
* Store type performance
* Weekly sales patterns

### Forecasting

A Prophet forecasting model was developed to predict future monthly sales over a 12-month period.

---

## Exploratory Data Analysis

### Monthly Sales Trend

![Monthly Sales Trend](images/monthly_sales_trend.png)

#### Insight

Sales exhibit clear seasonal fluctuations throughout the observation period, with recurring peaks and troughs indicating strong seasonality in customer purchasing behaviour.

---

### Promotion Impact Analysis

![Promotion Impact](images/promotion_impact.png)

#### Insight

Stores running promotional campaigns generated significantly higher average sales than stores without promotions.

### Key Finding

Promotions increased average sales by approximately **82%**, making promotions one of the strongest drivers of revenue growth.

---

### Store Type Performance

![Store Type Sales](images/store_type_sales.png)

#### Insight

Store Type B consistently generated the highest average sales performance, significantly outperforming all other store categories.

### Business Implication

Management should investigate the operational characteristics of Store Type B to identify best practices that can be replicated across other store formats.

---

### Weekly Sales Patterns

![Sales by Day](images/sales_by_day.png)

#### Insight

Sales were highest on Mondays and lowest on Sundays.

### Business Implication

This pattern reflects customer shopping behaviour and store operating schedules, providing valuable information for workforce and inventory planning.

---

## Sales Forecasting

### 12-Month Sales Forecast

![Sales Forecast](images/sales_forecast.png)

#### Forecast Summary

A Prophet forecasting model was trained on historical monthly sales data and used to generate a 12-month sales forecast.

### Key Findings

* Future sales are expected to maintain seasonal patterns.
* Revenue fluctuations are expected throughout the forecast horizon.
* Historical seasonal behaviour remains a significant predictor of future performance.

---

## Executive Dashboard

![Dashboard](images/dashboard.png)

### Dashboard Features

#### KPI Monitoring

* Total Sales
* Total Customers
* Average Daily Sales
* Number of Stores
* Promotion Lift Percentage

#### Business Insights

* Monthly Sales Trend Analysis
* Promotion Performance Analysis
* Store Type Performance Comparison
* Weekly Sales Analysis
* Future Sales Forecasting

#### Interactive Filters

* Year
* Store Type
* Promotion Status
* State Holiday

---

## Key Business Insights

### Promotions Drive Revenue

Promotional campaigns increased average sales by approximately 82%.

### Store Type B Outperforms

Store Type B achieved the highest average sales performance among all store categories.

### Monday Is the Strongest Sales Day

Customer activity is highest at the start of the week.

### Seasonal Sales Patterns Exist

Sales exhibit recurring seasonal fluctuations that should be considered when planning inventory and promotional campaigns.

---

## Recommendations

### Increase Promotional Activity

Promotions have a substantial positive effect on sales performance and should be strategically expanded during peak demand periods.

### Investigate Store Type B Success Factors

Operational practices and product strategies associated with Store Type B should be evaluated and replicated where appropriate.

### Optimize Inventory Planning

Forecast outputs should be incorporated into inventory planning processes to reduce stockouts and excess inventory.

### Improve Workforce Allocation

Staffing levels should be aligned with weekly demand patterns, particularly on high-volume days.

---

## Project Structure

```text
Retail-Sales-Forecasting-and-Executive-Dashboard/
│
├── data/
│   ├── train.csv
│   ├── store.csv
│   └── sales_forecast_output.csv
│
├── notebooks/
│   └── retail_sales_forecasting_analysis.ipynb
│
├── dashboard/
│   └── Sales_Forecasting_Dashboard.pbix
│
├── reports/
│   └── Retail_Sales_Forecasting_Report.pdf
│
├── images/
│   ├── monthly_sales_trend.png
│   ├── promotion_impact.png
│   ├── store_type_sales.png
│   ├── sales_by_day.png
│   ├── sales_forecast.png
│   └── dashboard.png
│
├── README.md
│
└── requirements.txt
```

---

## Results Summary

* Analysed 784,451 retail sales transactions.
* Evaluated sales performance across 1,115 stores.
* Identified promotions as a major driver of revenue growth.
* Built a 12-month forecasting model using Prophet.
* Developed an interactive Power BI executive dashboard.
* Generated actionable recommendations to improve business performance.

---

## Author

**Dustin Greenwood**

Mathematical Sciences Graduate | Data Analyst | Business Intelligence & Machine Learning Enthusiast

GitHub: https://github.com/dustingreenwood2-a11y
