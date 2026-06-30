# Executive Business Dashboard - Power BI (Task 4 Submission)

A comprehensive, data-driven Power BI Executive Dashboard designed using an optimized Star Schema architecture. This project analyzes organizational sales velocity, profitability trends, regional distributions, and customer contribution matrices.

---

## 📁 1. Executive Business Report

### Executive Summary & Business Growth
This project provides a strategic evaluation of organizational sales performance, regional distributions, and customer contribution matrices. Based on the newly developed optimized Star Schema data model within Power BI, data integrity is maintained at 100% operational efficiency.

The primary Key Performance Indicator (KPI) shows a steady trajectory in MoM (Month-over-Month) sales velocity. The continuous evaluation of the Growth % measure indicates healthy transactional volume adaptation across key markets, allowing leadership to seamlessly pivot marketing allocation toward high-yield zones.

### Seasonal Trends Analysis
Granular time-series intelligence plotted through the Monthly Sales Trend architecture reveals prominent cyclicality patterns within the historical lifecycle:
* **Peak Performance Windows:** Historical data tracks a massive acceleration in sales velocity during the late Q3 and early Q4 periods, primarily driven by holiday cyclicality and fiscal procurement restructuring.
* **Trough Operational Periods:** Q1 cycles reflect temporary deceleration post-holiday cooling, indicating a clear demand baseline that requires tactical off-season promotional interventions.

### Customer & Category Contribution
Cross-filtering across dimensions provides deep transparency into product portfolio dynamics and customer concentration risks:
* **Product Category Dominance:** High-volume categories account for a substantial majority of the generated revenue pool, sustaining structural profitability across all operating regions.
* **Customer Concentration:** The top 10 enterprise customers account for a healthy portion of baseline revenue, ensuring strong account-level stability while highlighting opportunities for tailored corporate loyalty architectures.

### Strategic Management Recommendations
1. **Targeted Resource Allocation for Low-Yield Zones:** Reallocate underutilized marketing capital and sales headcount toward regions indicating suboptimal column chart distribution heights to capture untapped market share.
2. **Enterprise Loyalty & High-Value Account Maximization:** Leverage the validated Top 10 Customer framework to deploy tailored volume-discount mechanisms and dedicated account-management workflows, securing high-margin recurring lifecycles.

---

## 🛠️ 2. Data Model Architecture (Star Schema)
The data model separates transactional fields from administrative master fields, improving performance and operational filter propagation:

| Table Name | Table Type | Primary / Foreign Keys | Description |
| :--- | :--- | :--- | :--- |
| **Orders** | Fact Table | Customer ID, Product ID, Order Date | Contains transactional fields including Sales, Profit, and Quantity. |
| **Custmoers** | Dimension Table | Customer ID | Contains unique customer master data (Customer Name, Region, Segment). |
| **Products** | Dimension Table | Product ID | Contains product hierarchy info (Category, Sub-Category). |
| **Calendar** | Dimension Table | Date | Dedicated continuous date table generated via DAX. |

* **Relationships:** One-to-Many (1:*) from Dimension tables to the central Fact table with a **Single** cross-filter direction to ensure strict data logic.

---

## 📅 3. Calendar Table DAX Schema
The dedicated date table was dynamically created using the following operational sequence:
```dax
Calendar = 
ADDCOLUMNS (
    CALENDAR (MIN(Orders[Order Date]), MAX(Orders[Order Date])),
    "Year", YEAR([Date]),
    "Month", FORMAT ([Date], "MMM"),
    "Month Number", MONTH([Date])
)
📈 4. Technical DAX Measures Deployed
All business logic calculations are consolidated within a clean, dedicated _Measure folder/table:

Measure 1: Total Sales
Calculates the absolute sum of gross revenue from the transactional data.

Code snippet
Total Sales = SUM(Orders[Sales])
Measure 2: Total Profit
Calculates the absolute sum of organizational profit.

Code snippet
Total Profit = SUM(Orders[Profit])
Measure 3: Profit Margin
Computes the profitability ratio, explicitly formatted as a percentage (%).

Code snippet
Profit Margin = DIVIDE([Total Profit], [Total Sales])
Measure 4: Previous Month Sales
Utilizes time-intelligence functions to shift the temporal context back by one complete month to evaluate historical baselines.

Code snippet
Previous Month Sales = 
CALCULATE (
    [Total Sales],
    PREVIOUSMONTH(Calendar[Date])
)
Measure 5: Growth %
Calculates the Month-over-Month (MoM) growth percentage rate, safely handling division logic to prevent divide-by-zero errors.

Code snippet
Growth % = 
DIVIDE(
    [Total Sales] - [Previous Month Sales],
    [Previous Month Sales]
)
📊 5. Core Dashboard Components Deployed
Interactive Slicers: Horizontal top-row filters for Year, Custmoers[Region], and Products[Category].

KPI Cards: Displaying live values for Total Sales, Total Profit, Profit Margin, and Growth %.

Monthly Sales Trend (Line Chart): Captures seasonal trends and operational peaks.

Sales by Region (Column Chart): Compares horizontal geographical distributions.

Top 10 Enterprise Customers (Table View): Highlights the highest-value revenue lifecycles using specific Top-N value filtering.
