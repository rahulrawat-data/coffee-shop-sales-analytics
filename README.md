# Coffee Shop Sales Analytics

SQL-based sales analysis for a multi-location coffee shop chain,
tracking monthly trends, peak hours, and product performance.

## Business Problem
Coffee shop chains need to understand when sales peak, which 
products drive revenue, and how locations compare — to make 
decisions on staffing, inventory, and promotions.

## Tools Used
- MySQL — all analysis and KPI calculations
- Dataset: Coffee Shop Transaction Data (2023)

## Key Analysis & Findings
- Month-over-Month sales growth calculated using 
  LAG window function across all months
- Weekday sales consistently outperform weekends
- Hour-of-day analysis identifies peak transaction windows
- Top 10 products ranked by revenue within coffee category
- Daily sales flagged as Above/Below monthly average
- Store location performance compared by total revenue

## SQL Techniques Used
- LAG() window function for MoM growth %
- CASE WHEN for day-type and sales status segmentation
- Subqueries with AVG() OVER() for dynamic benchmarking
- DATE functions: MONTH(), HOUR(), DAYOFWEEK()
- Aggregations with ROUND and CONCAT formatting

## How to Run
```bash
# Import update_Coffee_Shop_Sales.csv into MySQL
# Run Cofee_project_quaary.sql
```

## Files
- `Cofee_project_quaary.sql` — all analysis queries
- `update_Coffee_Shop_Sales.csv` — transaction dataset# coffee-shop-sales-analytics
