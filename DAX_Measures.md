# DAX Measures Documentation

## Executive Superstore Retail Business Intelligence Dashboard

## 1. Overview

This document describes the core DAX calculations used
to support retail performance analysis, financial
reporting, customer intelligence, and executive
decision-making.

## 2. Core Financial Measures

### Total Sales

```dax
Total Sales =
SUM('Superstore Sales'[Sales])
```

Business purpose: Measures total retail revenue.

### Total Profit

```dax
Total Profit =
SUM('Superstore Sales'[Profit])
```

Business purpose: Evaluates overall profitability.

### Profit Margin

```dax
Profit Margin =
DIVIDE([Total Profit], [Total Sales], 0)
```

Business purpose: Measures profitability relative
to revenue.

## 3. Customer and Operational Measures

### Total Orders

```dax
Total Orders =
DISTINCTCOUNT('Superstore Sales'[Order ID])
```

Business purpose: Measures transaction volume.

### Total Customers

```dax
Total Customers =
DISTINCTCOUNT('Superstore Sales'[Customer ID])
```

Business purpose: Measures the unique customer base.

### Average Order Value

```dax
Average Order Value =
DIVIDE([Total Sales], [Total Orders], 0)
```

Business purpose: Evaluates average revenue
generated per order.

## 4. Time Intelligence

### Prior Year Sales

```dax
Prior Year Sales =
CALCULATE(
    [Total Sales],
    SAMEPERIODLASTYEAR('DimDate'[Date])
)
```

Business purpose: Establishes a historical
revenue comparison.

### Sales YoY Growth %

```dax
Sales YoY Growth % =
VAR PriorSales = [Prior Year Sales]
RETURN
DIVIDE(
    [Total Sales] - PriorSales,
    PriorSales
)
```

Business purpose: Evaluates year-over-year
revenue growth.

### Prior Year Profit

```dax
Prior Year Profit =
CALCULATE(
    [Total Profit],
    SAMEPERIODLASTYEAR('DimDate'[Date])
)
```

### Profit YoY Growth %

```dax
Profit YoY Growth % =
VAR PriorProfit = [Prior Year Profit]
RETURN
DIVIDE(
    [Total Profit] - PriorProfit,
    PriorProfit
)
```

Business purpose: Evaluates changes in
profitability over time.

## 5. Executive KPI Results

| Performance Indicator | Dashboard Result |
|---|---:|
| Total Sales | $8.95M |
| Total Profit | $1.31M |
| Profit Margin | 14.66% |
| Total Orders | 6,455 |
| Total Customers | 2,703 |
| Total Units Sold | 130,064 |
| Average Order Value | $1.39K |
| Average Days to Ship | 2.03 |

## 6. Technical Competencies

- DAX measure development
- Time intelligence
- Filter context
- Financial performance analysis
- Customer intelligence
- Dimensional data modeling
- KPI development
- Business intelligence reporting
- Executive decision support

## 7. Data Model Architecture

The analytical model follows a star schema design.

Fact table:
- Superstore Sales

Dimension tables:
- DimDate
- DimCustomer
- DimProduct
- DimGeography

The model uses one-to-many relationships to
support dimensional filtering and analysis.

## 8. Conclusion

These analytical calculations demonstrate the
practical application of DAX and Power BI to
transform transactional retail data into
actionable business intelligence.

## Author

Abu Bakarr Jalloh

Data Analytics | Economics | Business Intelligence
