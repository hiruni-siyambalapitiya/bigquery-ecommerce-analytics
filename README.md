![Brazilian E-Commerce Sales Analytics](images/ecommerce-sales-banner.png)

# Brazilian E-Commerce Sales Analytics \| BigQuery, SQL & Power BI

An end-to-end data analytics project exploring the Brazilian E-Commerce
Public Dataset by Olist. The project uses **Google BigQuery, SQL and
Microsoft Power BI** to analyse sales performance, customer purchasing
behaviour, product performance and geographical trends, and to present
findings through an interactive, multi-page dashboard.

------------------------------------------------------------------------

## Project Overview

This project transforms raw e-commerce data into business-focused
insights. Data was loaded into Google BigQuery, explored and analysed
using SQL, and modelled in Power BI to develop an interactive dashboard.

The analysis focuses on sales and order trends, customer purchasing
frequency, product category performance, geographical distribution and
order fulfilment.

## Business Objectives

-   Evaluate overall sales and order performance.
-   Explore monthly sales and order trends.
-   Understand customer purchasing frequency and repeat purchases.
-   Identify high-performing products and product categories.
-   Examine customer and order distribution across Brazilian states.
-   Review order statuses and delivery performance.
-   Communicate findings through an interactive Power BI dashboard.

## Tools & Technologies

  -----------------------------------------------------------------------
  Tool                                Purpose
  ----------------------------------- -----------------------------------
  Google BigQuery                     Cloud data storage and SQL analysis

  SQL                                 Data exploration, joins,
                                      aggregations and business analysis

  Microsoft Power BI                  Data modelling, DAX measures and
                                      interactive visualisation

  GitHub                              Version control and project
                                      documentation

  Kaggle                              Dataset source
  -----------------------------------------------------------------------

## Dataset

**Brazilian E-Commerce Public Dataset by Olist**

-   Source: [Kaggle -- Brazilian E-Commerce Public
    Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
-   The dataset contains information about orders, customers, products,
    sellers, payments, reviews and related e-commerce activities.

### Main tables used

  -----------------------------------------------------------------------
  Table                               Description
  ----------------------------------- -----------------------------------
  `orders`                            Order details, purchase and
                                      delivery dates, and order statuses

  `order_items`                       Products included in orders, item
                                      prices and freight values

  `customers`                         Customer identifiers and
                                      geographical information

  `products`                          Product identifiers, categories and
                                      product attributes
  -----------------------------------------------------------------------

## Project Workflow

1.  **Data collection** -- Downloaded the Olist dataset from Kaggle.
2.  **Data loading** -- Uploaded the CSV files into Google BigQuery.
3.  **Data exploration** -- Examined table structures, columns, records
    and data characteristics using SQL.
4.  **Data analysis** -- Wrote SQL queries to investigate sales, orders,
    customers, products and geographical performance.
5.  **Data modelling** -- Connected the relevant tables in Power BI
    using relationships.
6.  **Dashboard development** -- Created KPI cards, charts, DAX
    calculations and interactive report pages.
7.  **Business interpretation** -- Reviewed the results and translated
    the analysis into business observations.

## SQL Analysis & Key Findings

The following results were obtained from the project analysis.

### 1. Overall Sales & Order Performance

  Metric                                  Result
  --------------------------- ------------------
  Total product sales value     R\$13,591,643.70
  Total orders                            99,441
  Total order items                      112,650
  Unique products sold                    32,951
  Total freight value            R\$2,251,909.54
  Average item price                   R\$120.65

**Business observation:** The dataset contains a substantial volume of
order and product activity. Product sales value is calculated from item
prices and excludes freight. It does not represent net profit.

### 2. Order Status Analysis

  Metric                         Result
  ---------------------------- --------
  Delivered orders               96,478
  Delivered order percentage     97.02%
  Canceled orders                   625
  Total recorded orders          99,441

**Business observation:** Most recorded orders have a delivered status.
Reviewing canceled and unavailable orders could help identify
opportunities to improve order fulfilment.

### 3. Monthly Sales Analysis

-   Highest sales month: **November 2017**
-   Sales in November 2017: **R\$1,010,271.37**
-   Orders in November 2017: **7,451**

**Business observation:** November 2017 recorded the highest sales and
order volume in the analysed period. This period could be examined
further to understand the factors contributing to the increase.

### 4. Customer Analysis

  Customer metric                           Result
  --------------------------------------- --------
  Unique customers with recorded orders     96,096
  Repeat customers                           2,997
  One-time customers                        93,099
  Repeat customer percentage                 3.12%

**Business observation:** The relatively low repeat-purchase percentage
indicates a potential customer-retention opportunity. Loyalty
programmes, personalised promotions and targeted marketing could be
explored to encourage repeat purchases.

### 5. Geographical Analysis

The highest order volumes were recorded in:

1.  São Paulo (SP)
2.  Rio de Janeiro (RJ)
3.  Minas Gerais (MG)

**Business observation:** These states represent important markets in
the analysed dataset and may be useful priorities when considering
marketing and operational planning.

### 6. Product Category Analysis

Top-performing categories by product sales value:

  Product category            Sales value (BRL)
  ------------------------- -------------------
  Beauty & Health               R\$1,258,681.34
  Watches & Gifts               R\$1,205,005.68
  Bed, Bath & Table             R\$1,036,988.68
  Sports & Leisure                R\$988,048.97
  Computers & Accessories         R\$911,954.32

**Business observation:** Beauty & Health recorded the highest sales
value among the categories listed in the analysis. Category-level
performance can help inform product and marketing decisions.

## Power BI Dashboard

The interactive Power BI report contains four pages designed to present
the analysis from different business perspectives.

### 1. Executive Overview

Provides a high-level summary of e-commerce performance.

-   Total Sales
-   Total Orders
-   Total Customers
-   Average Order Value
-   Monthly Sales Trend
-   Order Status Distribution
-   Sales by Product Category

### 2. Sales Analysis

Explores revenue trends, order volume and order status performance.

-   Monthly Orders Trend
-   Monthly Sales Revenue
-   Orders by Status

### 3. Product Analysis

Examines product category performance and product-level sales.

-   Sales by Product Category
-   Top 10 Products by Sales
-   Product Category Sales Distribution
-   Unique Products Sold by Category

### 4. Customer Insights

Explores customer purchasing frequency and geographical distribution.

-   Total Repeat Customers
-   Total One-Time Customers
-   Customer Purchase Frequency
-   Customers by State
-   Customer Distribution by State

### Dashboard screenshots

Add the exported dashboard screenshots to the repository and use the
following paths, updating the filenames if necessary:

  Dashboard page       Screenshot
  -------------------- --------------------------------
  Executive Overview   `images/overview.png`
  Sales Analysis       `images/sales-analysis.png`
  Product Analysis     `images/product-analysis.png`
  Customer Insights    `images/customer-insights.png`

```{=html}
<!-- Once the screenshots are added, you can display them below:
![Executive Overview](images/overview.png)
![Sales Analysis](images/sales-analysis.png)
![Product Analysis](images/product-analysis.png)
![Customer Insights](images/customer-insights.png)
-->
```
## SQL Concepts Practised

-   SELECT, WHERE, GROUP BY and ORDER BY
-   Aggregate functions: COUNT, SUM and AVG
-   DISTINCT and COUNTIF
-   INNER JOIN and LEFT JOIN
-   Common Table Expressions (CTEs)
-   CASE statements
-   Window functions
-   Date functions
-   Business KPI calculations

## Repository Structure

``` text
bigquery-ecommerce-analytics/
│
├── README.md
│
├── images/
│   ├── ecommerce-sales-banner.png
│   ├── overview.png
│   ├── sales-analysis.png
│   ├── product-analysis.png
│   └── customer-insights.png
│
├── sql/
│   ├── 01_data_exploration.sql
│   ├── 02_order_analysis.sql
│   ├── 03_customer_analysis.sql
│   ├── 04_sales_analysis.sql
│   └── 05_product_analysis.sql
│
├── documentation/
│   ├── business_requirements.md
│   ├── data_dictionary.md
│   └── business_insights.md
│
└── dashboard/
    └── powerbi_dashboard_screenshots/
```

*The structure above is the intended repository layout. Update it to
match the files actually committed to GitHub.*

## Key Learning Outcomes

-   Gained practical experience using Google BigQuery for cloud-based
    data analysis.
-   Developed SQL skills for data exploration, joins and business
    analysis.
-   Worked with related e-commerce tables and Power BI data
    relationships.
-   Practised developing business KPIs and interpreting analytical
    results.
-   Built a multi-page interactive dashboard using Microsoft Power BI.
-   Translated data findings into business observations and potential
    opportunities.

## Project Status

**Completed -- Initial analysis and Power BI dashboard development.**

The SQL exploration and business analysis were completed, and the
four-page Power BI dashboard was developed. The repository documentation
and screenshot organisation can be updated as the portfolio is
finalised.

## Author

**Hiruni Siyambalapitiya**\
BSc (Hons) in Information Technology

Interested in Data Analytics, Business Intelligence and Data-Driven
Solutions.

-   [LinkedIn](https://www.linkedin.com/in/hiruni-siyambalapitiya/)
-   [GitHub](https://github.com/hiruni-siyambalapitiya)
-   [Portfolio](https://hirunisiyambalapitiyaportfolio.lovable.app)

------------------------------------------------------------------------

*This project was developed for learning and portfolio purposes using
the publicly available Olist dataset. Findings describe the analysed
dataset and should not be interpreted as verified current business
performance.*
