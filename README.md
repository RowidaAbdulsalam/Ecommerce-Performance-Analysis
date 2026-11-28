# E-commerce Performance Analysis | Power BI

An interactive Power BI project focused on analyzing the performance of an e-commerce store through sales, customer behavior, profitability, and geographical and operational insights.

## Project Overview

This project explores e-commerce data to understand business performance, identify patterns, and generate insights that can support better decision-making.

The analysis covers sales performance, customer purchasing behavior, product profitability, geographical distribution, delivery operations, and order cancellations.

## Tools & Technologies

- **Power BI** – Dashboard development and data visualization
- **DAX** – Measures and business calculations
- **Data Modeling** – Relationships between data tables

## Dashboard Pages

### Overview
![Overview](Screenshots/Overview.png)

### Sales Analysis
![Sales](Screenshots/Sales.png)

### Customer Analysis
![Customers](Screenshots/Customers.png)

### Geography & Operations
![Geography & Operations](Screenshots/Geography-Operations.png)

### 1. Overview
Provides a general view of the store's performance through key performance indicators and sales trends.

### 2. Sales Analysis
Explores:
- Sales before discounts and net revenue.
- Discounts and estimated profit.
- Profit margins across product categories.
- Sales patterns across different customer segments.
- The relationship between discounts and sales performance.

### 3. Customer Analysis
Explores:
- Customer demographics and age groups.
- New and returning customers.
- Top customers by spending and completed orders.
- Customer purchasing behavior and payment methods.

### 4. Geography & Operations
Explores:
- Order distribution across cities and regions.
- Average delivery duration by region.
- Average shipping cost by region.
- Order cancellation rates.
- Value of cancelled orders across regions.

## Key Analytical Findings

- Higher discounts did not consistently correspond to higher sales, so the available data does not establish a clear relationship between discount levels and sales performance.
- The Qassim region recorded the highest cancellation rate (9.02%).
- The Southern region recorded the highest value of cancelled orders (approximately 3.25M).
- Cancellation rate and cancelled order value provide different perspectives on the scale of the cancellation problem.
- Delivery duration and shipping costs were relatively similar across regions.

## Business Recommendations

- Evaluate discount strategies based on their impact on sales and profitability.
- Develop customer retention strategies for returning customers.
- Investigate the reasons behind high cancellation rates in specific regions.
- Monitor delivery performance and shipping costs across geographical areas.
- Use customer purchasing patterns to improve marketing strategies.

## Repository Structure

```text
Ecommerce-Performance-Analysis/
│
├── Dashboard/
│   └── Ecommerce-Analysis.pbix
│
├── Screenshots/
│   ├── Overview.png
│   ├── Sales.png
│   ├── Customers.png
│   └── Geography-Operations.png
│
└── README.md
```

## Notes & Limitations

- The analysis identifies patterns and associations; it does not establish causation between discounts and sales.
- The reasons behind order cancellations cannot be determined without additional cancellation data.
- Estimated profit is calculated using net revenue from completed and shipped orders minus costs across all orders, including cancelled orders. It should not be interpreted as accounting net profit.

---

**Project Type:** Data Analytics | Business Intelligence  
**Tool:** Microsoft Power BI
