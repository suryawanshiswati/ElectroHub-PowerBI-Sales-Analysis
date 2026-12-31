# Data Model – ElectroHub Sales Analysis

## 1. Overview

The ElectroHub Sales Analysis project uses a relational data model in Microsoft Power BI to organise sales transactions and their associated product, customer, and promotion information.

The model follows a **Star Schema approach**, with a central fact table connected to three dimension tables.

The objective is to create a structured model that supports efficient data analysis, DAX calculations, filtering, and interactive reporting.

## 2. Data Model Architecture

The model consists of four tables:

### Fact Table

**Fact_Table**

The Fact_Table is the central table containing transactional sales information.

Important columns include:

| Column | Description |
|---|---|
| Order ID | Unique identifier for an order |
| Date | Date of the sales transaction |
| CustomerID | Customer reference |
| Product ID | Product reference |
| PromotionID | Promotion reference |
| Units Sold | Quantity of products sold |
| Price Per Unit | Price of one unit |
| Total Sales | Total sales amount |
| Discount Percentage | Discount percentage applied |
| Discount Value | Monetary value of the discount |
| Net Sales | Sales amount after discount |
| Profit | Profit generated from the transaction |

### Dimension Tables

**1. Dim Product**

Contains product-related information used to analyse product performance.

**2. Dim Customers**

Contains customer-related attributes used to analyse customer purchasing behaviour.

**3. Dim Promotion**

Contains promotion-related information used to analyse discount and promotional performance.

## 3. Table Relationships

The model connects the three dimension tables to the central Fact_Table.

| Dimension Table | Fact Table Key | Relationship |
|---|---|---|
| Dim Product | Product ID | One-to-Many |
| Dim Customers | CustomerID | One-to-Many |
| Dim Promotion | PromotionID | One-to-Many |

The dimension tables provide descriptive information, while the fact table stores the transactional sales data.

### Relationship Configuration

- Cardinality: One-to-Many (1:*)
- Cross-filter direction: Single
- Dimension tables act as the lookup side.
- Fact_Table acts as the many side.

This structure supports filtering and analysis across products, customers, and promotions.

## 4. Star Schema Design

The star schema helps organise the data into:

- **Fact table:** Stores measurable business transactions.
- **Dimension tables:** Provide descriptive attributes for analysing those transactions.

Benefits of this approach include:

- Simplified data relationships.
- Easier DAX measure development.
- Improved report filtering and navigation.
- Better organisation of analytical data.
- Reduced complexity compared with unnecessarily interconnected tables.

## 5. Data Modelling Considerations

The following modelling principles are important for maintaining data quality and reliability:

1. Dimension table keys should contain unique values.
2. Fact table foreign keys should match valid dimension keys, or be handled through an appropriate unknown-member strategy.
3. Relationships should have the correct cardinality.
4. Single-direction filtering should be preferred unless a specific requirement justifies another configuration.
5. Appropriate data types should be assigned to columns.
6. Date fields should be suitable for time-based analysis.

## 6. Current Model Scope

The current model contains:

- One central fact table.
- Three dimension tables.
- One-to-many relationships between the dimension tables and the fact table.

The transaction Date column is currently stored in Fact_Table. A dedicated Date dimension can be considered if additional time-intelligence requirements or more advanced date analysis are introduced.

## 7. Data Model Diagram

![ElectroHub Data Model](https://github.com/suryawanshiswati/ElectroHub-PowerBI-Sales-Analysis/blob/main/Screenshots/Data-Model.png)


## 8. Conclusion

The ElectroHub data model provides the foundation for analysing sales, profitability, product performance, customer behaviour, and promotional activities.

A well-structured data model helps ensure that Power BI reports and DAX calculations produce meaningful and reliable business insights.
