## Executive Dashboard Preview

![Executive Superstore Retail Dashboard](SuperStore%20Retail%20Dashboard%20Full.png)

The executive dashboard provides a consolidated view of retail sales, profitability, customer segmentation, regional performance, product performance, and historical sales trends.
## Star Schema Data Model

![Superstore Data Model](Superstore_data_model.png)

The dimensional data model consists of one central fact table and four dimension tables:

- Superstore Sales (Fact Table)
- DimProduct
- DimCustomer
- DimGeography
- DimDate

The model uses one-to-many relationships and single-direction filtering to support DAX calculations, time intelligence, profitability analysis, and interactive business reporting.

---

# Executive Superstore Retail Business Intelligence Dashboard

## Project Overview

An end-to-end retail business intelligence project designed to transform transactional data into actionable executive insights using Microsoft Power BI, Power Query, DAX, and dimensional data modeling.

The dashboard analyzes approximately $8.95 million in retail sales, evaluating profitability, customer segmentation, regional performance, product performance, shipping efficiency, and historical sales trends.

## Business Objectives

- Monitor key retail performance indicators.
- Identify profitable and underperforming product categories.
- Evaluate regional and state-level sales performance.
- Analyze customer segmentation and profitability.
- Compare current and prior-year sales.
- Support evidence-based strategic business decisions.

## Executive KPI Summary

| Key Performance Indicator | Result |
|---|---:|
| Total Sales | $8.95M |
| Total Profit | $1.31M |
| Profit Margin | 14.66% |
| Total Orders | 6,455 |
| Total Customers | 2,703 |
| Total Units Sold | 130,064 |
| Average Order Value | $1,386.84 |
| Average Days to Ship | 2.03 Days |

## Tools and Technologies

- Microsoft Power BI Desktop
- Power BI Service
- Power Query
- Data Analysis Expressions (DAX)
- DAX Query View
- Dimensional Data Modeling
- GitHub

## Technical Methodology

### 1. Data Preparation

- Data cleaning and transformation
- Data type standardization
- Preparation of transactional fields
- Creation of analytical dimensions

### 2. Data Modeling

The project uses a dimensional data model consisting of:

- Superstore Sales fact table
- Date dimension
- Customer dimension
- Product dimension
- Geography dimension

### 3. DAX Calculations

Calculated measures include:

- Total Sales
- Total Profit
- Profit Margin
- Total Orders
- Total Customers
- Total Units Sold
- Average Order Value
- Average Days to Ship
- Prior Year Sales
- Year-over-Year Sales Growth
- Year-over-Year Profit Growth

### 4. Data Validation

DAX Query View was used to reconcile dashboard measures against direct aggregations of the underlying sales table.

Validation included sales, profit, distinct orders, distinct customers, units sold, and average shipping days.

### 5. Interactive Visualization

The executive dashboard includes:

- Eight executive KPI cards
- Monthly sales and profit trends
- Sales and profit by department
- Regional performance analysis
- Customer segmentation analysis
- Product category rankings
- Profitability and loss analysis
- Customer segment profit margins
- Current versus prior-year sales
- Top 10 states using a lollipop chart

Interactive slicers include Year, Region, Department, and Customer Segment.

## Key Business Insights

- The business generated approximately $8.95 million in revenue and $1.31 million in profit.
- Technology was the leading department by total sales.
- Small Business customers achieved the highest overall profit margin.
- Tables and Bookcases recorded negative profitability.
- The East region generated the highest overall sales.
- November showed the strongest aggregate monthly sales.
- Massachusetts, Texas, and California were among the leading states by overall sales.

## Strategic Recommendations

1. Investigate pricing, discounting, and costs associated with loss-making products.
2. Prioritize profitable customer segments.
3. Strengthen inventory planning ahead of peak sales periods.
4. Evaluate regional performance to identify expansion opportunities.
5. Monitor shipping efficiency and average order value.
6. Establish regular KPI reviews to support management decisions.

## Professional Skills Demonstrated

- Business Intelligence
- Data Analytics
- Data Cleaning and Transformation
- DAX Development
- Data Modeling
- KPI Development
- Data Quality Validation
- Financial and Profitability Analysis
- Executive Dashboard Design
- Business Storytelling
- Strategic Decision Support

## Project Status

- Data preparation: Completed
- Data modeling: Completed
- Dashboard development: Completed
- Core KPI validation: Completed
- Power BI Service publication: Completed
- Public interactive access: Pending administrator permission

## Author

Abu Bakarr Jalloh

- M.S. Data Analytics — Coursework Completed
- B.Sc. Economics (Honors)
- Business Analytics Certificate
- Cybersecurity Certificate

Professional interests: Data Analytics, Business Intelligence, Economics, and Business Analytics.

## Conclusion

This project demonstrates the practical application of data analytics and business intelligence to transform retail data into meaningful insights that support operational improvement, profitability analysis, and strategic decision-making.

