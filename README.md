## Global E-Commerce Sales Excel Project

### Project Overview

This project analyses a global e-commerce sales dataset of **2,000 orders** using Advanced Excel. The aim was to identify where sales, profit, discounts, and operational costs affect business performance across regions, product categories, customer segments, and payment methods.

The final output is an interactive Excel dashboard built with PivotTables, PivotCharts, slicers, timeline filters, helper columns, and automated data quality checks.

---

### Business Problem

The business needed to understand where profit was being eroded despite strong sales performance.

The analysis focused on three core questions:

- Which categories, regions, and products drive the most sales and profit?
- Are discounts improving performance or damaging margins?
- Is the dataset reliable enough for analysis before building dashboards?

---

### Key Findings

- The dataset covered **2,000 orders** and generated **$484K total sales**.
- Overall profit margin was **32.79%**.
- **Office Supplies** had the weakest profit margin at **17.1%**, compared with **Technology at 34.6%**.
- High-discount orders generated only **$3,297 profit**, while low-discount orders generated **$79,062 profit**.
- The analysis showed that aggressive discounting was damaging profitability instead of creating meaningful profit growth.

---

### Excel Techniques Used

- Excel Tables for structured data management
- Data quality checks using formulas
- `IF`, `IFS`, `IFERROR`, `OR`, and `COUNTIF`
- Date validation and monthly trend preparation
- Profit margin and discount band helper columns
- PivotTables for multi-angle business analysis
- PivotCharts for dashboard visuals
- Slicers and timeline filters for interactivity
- Conditional formatting for issue detection

---

### Data Quality Framework

Before analysis, I built **7 automated checks** across the raw dataset:

1. Duplicate Order ID detection  
2. Missing value check  
3. Date validation  
4. Quantity validation  
5. Negative sales check  
6. Invalid discount flag  
7. Profit vs loss classification  

This ensured the data was validated before being used in the analysis layer.

---

### PivotTable Analysis

I built **8 PivotTables** to analyse the dataset from different business angles:

1. Sales by region  
2. Profit by product category with margin percentage  
3. Customer segment performance  
4. Monthly sales trend from 2023 to 2025  
5. Top 10 products by sales  
6. Bottom 10 products by profit  
7. Discount band impact on profit  
8. Payment method analysis  

Each PivotTable was used to answer a specific business question rather than simply summarising the data.

---

### Dashboard Features

The dashboard includes:

- Total Sales
- Total Profit
- Profit Margin %
- Total Orders
- Average Order Value
- Average Discount %
- Monthly Sales Trend
- Sales by Region
- Sales by Product Category
- Profit by Category
- Top 10 Products by Sales
- Discount Band vs Profit
- Payment Method Analysis

Interactive slicers allow filtering by:

- Region
- Country
- Product Category
- Customer Segment
- Payment Method

A timeline filter allows date-based analysis by order date.

---

### Business Impact

This project shows how Advanced Excel can be used to move from raw transactional data to a clean, interactive business dashboard. The analysis identified margin erosion in low-performing categories and showed that high-discount orders were producing weak profit returns.

The project demonstrates practical Excel skills required for data analyst roles, including data validation, analytical modelling, PivotTable reporting, dashboard design, and business insight generation.
