# Panadol Global Performance Dashboard

## Overview
This Power BI project analyzes the global sales performance of Panadol products across multiple regions. The dashboard provides insights into sales trends, product performance, and market distribution to support strategic decision-making.

## Dataset
The dataset `PanadolGlobalDataset.xlsx` includes:
- Product details and categories
- Sales revenue, units sold, and profit margins
- Country and regional data
- Time-based sales records

## Dashboard Features
- Interactive visuals for regional and product-wise performance
- Dynamic filters for country, year, and product category
- KPIs showing total revenue, profit, and growth percentage
- Trend analysis for monthly and yearly sales
- Drill-through pages for detailed regional insights

## DAX & Calculations
The following key DAX measures were used to create KPIs and visuals in the dashboard:

- **Total Sales** = `SUM(Sales[Revenue])`
- **Total Units Sold** = `SUM(Sales[Quantity])`
- **Total Profit** = `SUM(Sales[Profit])`
- **Profit Margin %** = `DIVIDE(SUM(Sales[Profit]), SUM(Sales[Revenue])) * 100`
- **YoY Sales Growth %** =
  ```DAX
  VAR CurrentYear = SUM(Sales[Revenue])
  VAR LastYear = CALCULATE(SUM(Sales[Revenue]), SAMEPERIODLASTYEAR(Date[Date]))
  RETURN DIVIDE(CurrentYear - LastYear, LastYear) * 100
  ```
- **Average Selling Price** = `DIVIDE(SUM(Sales[Revenue]), SUM(Sales[Quantity]))`
- **Top Product / Region Ranking** = `RANKX(ALL(Sales[Product]), [Total Sales], , DESC)`

## Tools Used
- Microsoft Excel (data preparation)
- Microsoft Power BI (data modeling & visualization)

## How to Use
1. Open `Panadol Global Sales Dashboard.pbix` in Power BI Desktop.
2. Refresh the data connection with `PanadolGlobalDataset.xlsx`.
3. Explore interactive visuals using filters and slicers.

## Author
**Name:** Musawer Hussain  
**Email:** musawerhussain10@gmail.com
