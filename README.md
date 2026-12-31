# ElectroHub – Power BI Sales Data Analysis

An end-to-end Power BI project focused on analysing retail sales performance, product profitability, customer behaviour and business trends through interactive dashboards.

## Project Overview

ElectroHub is an electronics and retail sales analysis project developed using Microsoft Power BI.

The objective is to transform sales transaction data into meaningful business insights that help management understand sales performance, identify profitable products, analyse customer locations and evaluate promotional effectiveness.

This project was completed as part of the Data Analyst Bootcamp by Krish Naik on Udemy and is being documented as part of my Data Analytics portfolio.
## Repository Structure

```text
ElectroHub-PowerBI-Sales-Analysis/
│
├── README.md
│
├── PowerBI-Project/
│   └── ElectroHub_Sales_Analysis.pbix
│
├── Screenshots/
│   ├── Overview.png
│   ├── Top-Bottom-5.png
│   ├── Period-Comparison.png
│   ├── Order-Details.png
│   └── Data-Model.png
│
└── Documentation/
    ├── Business-Requirements.md
    ├── Data-Model.md
    ├── DAX-Measures.md
    └── Business-Insights.md
```

### Folder Description

| File / Folder | Purpose |
|---|---|
| `README.md` | Project overview, objectives and documentation |
| `PowerBI-Project/` | Power BI report file, when permitted for distribution |
| `Screenshots/` | Dashboard and data model screenshots |
| `Documentation/` | Detailed project requirements, data modelling, DAX measures and business insights |

**Note:** The original Udemy course dataset is not included in this repository because its public redistribution permission has not been confirmed.

## Business Objectives

The project addresses the following eight business requirements:

1. Identify the Top 5 and Bottom 5 products by Sales, Profit and Quantity Sold.
2. Analyse sales trends across daily, monthly, quarterly and yearly periods.
3. Understand the relationship between Sales and Profit.
4. Compare Sales, Profit and Quantity Sold across two user-selected periods.
5. Analyse the average discount offered across discount categories.
6. Calculate the total number of unique orders.
7. Display detailed order-level information with interactive filters.
8. Analyse sales performance across different cities.

## Tools & Technologies

- **Microsoft Power BI Desktop** – Dashboard development and data visualisation.
- **Power Query** – Data cleaning and transformation.
- **DAX (Data Analysis Expressions)** – Measures and business calculations.
- **Data Modelling** – Star Schema and table relationships.
- **GitHub** – Project documentation and version control.

## Dataset Description

The dataset was provided as part of the Udemy Data Analyst Bootcamp.

The project uses four main tables:

| Table | Description |
|---|---|
| Fact_Table | Sales transaction records and numerical measures |
| Dim Product | Product details and product categories |
| Dim Customers | Customer details and geographical information |
| Dim Promotion | Promotion names, discount types and promotional information |

### Important Fact Table Fields

- Order ID
- Date
- CustomerID
- Product ID
- PromotionID
- Units Sold
- Price Per Unit
- Total Sales
- Discount Percentage
- Discount Value
- Net Sales
- Profit

*Note: The original course dataset is not redistributed in this repository. Please refer to the course resources for dataset access.*

## Data Modelling

The project follows a Star Schema approach with a central Fact Table connected to three dimension tables.

**Fact Table:** Fact_Table

**Dimension Tables:**
- Dim Product
- Dim Customers
- Dim Promotion

The dimension tables provide descriptive information, while the fact table contains transactional information and numerical business measures.

The model uses one-to-many relationships from the dimension tables to the fact table.

## DAX Measures

DAX is used to calculate business performance indicators and support interactive reporting.

### Total Orders

```dax
Total Orders =
DISTINCTCOUNT(Fact_Table[Order ID])
```

This measure counts unique orders instead of counting individual transaction rows.

Other measures used in the project include:

- Total Sales
- Total Profit
- Total Quantity Sold
- Net Sales
- Average Discount
- Period-based sales and profit comparisons

## Dashboard Pages

The report contains five pages:

### 1. Overview
Provides a summary of business performance, including sales trends, sales by city, promotional discount analysis and key performance indicators.

### 2. Top & Bottom 5 Products
Identifies the highest- and lowest-performing products based on sales, profit and quantity sold.

### 3. Sales, Profit & Quantity Comparison
Allows users to compare business performance between two selected periods.

### 4. Edit Interactions
Demonstrates and tests the behaviour of visual interactions and filtering within the report.

### 5. Table Visual
Provides detailed order-level information with filters for dates, customers, products and promotions.

## Dashboard Screenshots

Project screenshots will be maintained in the `Screenshots/` directory.

| Dashboard | Screenshot |
|---|---|
| Overview | `Screenshots/Overview.png` |
| Top & Bottom 5 Products | `Screenshots/Top-Bottom-5.png` |
| Period Comparison | `Screenshots/Period-Comparison.png` |
| Order Details | `Screenshots/Order-Details.png` |
| Data Model | `Screenshots/Data-Model.png` |

## Key Business Insights

This section will document findings after validating the final dashboard results.

The analysis will investigate:

- Best- and worst-performing products.
- Sales and profit trends over time.
- Differences in performance across selected periods.
- Promotional discount patterns.
- Geographical sales performance.

*Actual numerical findings and business recommendations will be added after completing the final data validation.*

## Business Value

This analysis is designed to help management:

- Identify products that contribute most to business performance.
- Monitor profitability alongside revenue.
- Understand sales trends and seasonal patterns.
- Evaluate promotional discount strategies.
- Compare business performance across different periods.
- Explore geographical sales distribution.

## How to Explore the Project

1. Obtain the original dataset through the Udemy course resources.
2. Open Microsoft Power BI Desktop.
3. Obtain the Power BI project file separately if and when it is made available for sharing.
4. Connect the required dataset and verify the data model.
5. Explore the report pages and interact with the filters and slicers.


*This project is part of my practical learning journey in Data Analytics, with an emphasis on applying technical skills to real-world business problems.*
