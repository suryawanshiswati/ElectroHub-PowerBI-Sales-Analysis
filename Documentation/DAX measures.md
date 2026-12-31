# DAX Measures – ElectroHub Sales Analysis

## 1. Overview

DAX (Data Analysis Expressions) is used in Power BI to create calculations and business metrics for analysing sales performance, profitability, order volume, and product demand.

This document explains the DAX measures implemented in the ElectroHub Sales Analysis project.

## 2. Core Business Measures

### 2.1 Sum Dim

```dax
Sum Dim =
SUM(Fact_Table[Net Sales])
```

**Purpose:** Calculates total Net Sales within the current filter context.

### 2.2 Sum of Net Sales

```dax
Sum of Net Sales =
CALCULATE(
    SUM(Fact_Table[Net Sales]),
    ALL('Date Table1'),
    USERELATIONSHIP(
        'Date Table2'[Date],
        Fact_Table[Date (dd/mm/yyyy)]
    )
)
```

**Purpose:** Calculates Net Sales using the relationship between Date Table2 and Fact_Table, while removing filters from Date Table1.

### 2.3 Total Orders

```dax
Total Orders =
DISTINCTCOUNT(Fact_Table[Order ID])
```

**Purpose:** Calculates the number of unique orders, avoiding duplicate counts when an order contains multiple transaction rows.

### 2.4 Total Profit

```dax
Total Profit =
CALCULATE(
    SUM(Fact_Table[Profit]),
    ALL('Date Table1'),
    USERELATIONSHIP(
        'Date Table2'[Date],
        Fact_Table[Date (dd/mm/yyyy)]
    )
)
```

**Purpose:** Calculates total profit using the Date Table2 relationship while removing filters from Date Table1.

### 2.5 Total Quantity Sold

```dax
Total Quantity Sold =
CALCULATE(
    SUM(Fact_Table[Units Sold]),
    ALL('Date Table1'),
    USERELATIONSHIP(
        'Date Table2'[Date],
        Fact_Table[Date (dd/mm/yyyy)]
    )
)
```

**Purpose:** Calculates total units sold using the Date Table2 relationship while removing filters from Date Table1.

## 3. DAX Functions Used

| DAX Function | Purpose |
|---|---|
| SUM() | Adds numerical values from a column. |
| DISTINCTCOUNT() | Counts unique values in a column. |
| CALCULATE() | Evaluates an expression under a modified filter context. |
| ALL() | Removes filters from a specified table or column. |
| USERELATIONSHIP() | Activates an existing inactive relationship for a calculation. |

## 4. Date-Based Analysis

The project uses two date tables to support independent date selections and period comparisons.

The measures use `USERELATIONSHIP()` to activate the relevant date relationship during calculation.

Using `ALL('Date Table1')` removes the filters applied to the first date table, allowing the second date selection to control the calculation.

## 5. Business Applications

These measures support the following analysis:

- Net Sales performance.
- Profitability analysis.
- Unique order volume.
- Product quantity sold.
- Date-based sales and performance comparisons.

## 6. Validation

The DAX measures should be validated by:

1. Comparing results with the underlying transaction data.
2. Testing different date selections.
3. Checking that the two date slicers operate independently.
4. Verifying product, customer, and promotion filters.
5. Checking whether the measures return expected results when no date is selected.

## 7. Conclusion

The DAX measures provide the calculation foundation for the ElectroHub Power BI report. Functions such as `CALCULATE()`, `ALL()`, and `USERELATIONSHIP()` demonstrate the use of filter-context modification and relationship management in Power BI.
