# Sales Performance Dashboard (Power BI)

An interactive 2-page Power BI dashboard analysing sales, profit, and discounts for the Superstore dataset (2014–2017).

## Business questions
- How are sales, profit, and margin trending over time?
- Which categories, products, and states perform best and worst?
- Where do discounts hurt profit?

## Dashboard preview
📄 [View the full report as PDF](Sales-Performance-Dashboard.pdf)

### Executive Overview
![Executive Overview](images/01-executive-overview.png)

### Product & Region
![Product & Region](images/02-product-region.png)

## Data model
Star schema: a Sales fact table connected to Customers, Products, and Date dimensions.

![Data model](images/03-data-model.png)

## What I did
1. Loaded the Superstore CSV and cleaned it in Power Query (fixed US-format dates with an en-US locale, set data types).
2. Split the flat file into Sales, Customers, and Products tables.
3. Built a Date table in DAX and marked it as a date table.
4. Wrote DAX measures: Total Sales, Total Profit, Profit Margin %, Total Orders, Avg Order Value, Sales LY, YoY Growth %, Sales YTD, Avg Discount.
5. Designed 2 report pages with slicers and cross-filtering.

## Key insights
- (Add 3 to 4 findings from your dashboard.)

## Tools
Power BI Desktop, Power Query (M), DAX

## Data source
[Superstore Dataset on Kaggle](PASTE-THE-KAGGLE-LINK-HERE)

## How to open
Download `Sales Performance Dashboard.pbix` and open it in Power BI Desktop (Windows).
