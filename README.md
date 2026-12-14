# Sales Performance Dashboard (Power BI)

An interactive 2-page Power BI dashboard analysing sales, profit, and discounts for the Superstore dataset (2014–2017).

## Business questions
- How are sales, profit, and margin trending over time?
- Which categories, products, and states perform best and worst?
- Where do discounts hurt profit?

## Dashboard preview

### Executive Overview
![Executive Overview](01-executive-overview.png)

### Product & Region
![Product & Region](02-product-region.png)

## Data model
Star schema: a Sales fact table connected to Customers, Products, and Date dimensions.

![Data model](03-data-model.png)

## What I did
1. Loaded the Superstore CSV and cleaned it in Power Query (fixed US-format dates using the en-US locale, set data types).
2. Split the flat file into Sales, Customers, and Products tables.
3. Built a Date table in DAX and marked it as a date table.
4. Wrote DAX measures: Total Sales, Total Profit, Profit Margin %, Total Orders, Avg Order Value, Sales LY, YoY Growth %, Sales YTD, Avg Discount.
5. Designed 2 report pages with slicers and cross-filtering.

## Key insights
- **Sales grew from 2014 to 2017.** Total sales reached about $2.30M and profit about $286K, a 12.5% margin. Sales dipped slightly in 2015 ($470K vs. $484K), then grew to $609K in 2016 and $733K in 2017.
- **Strong seasonality.** Sales rise sharply in the last quarter, with November the peak, so inventory and marketing should be planned around Q4.
- **Technology leads in sales and profit.** Furniture has similar sales to Office Supplies but a much lower profit, which points to a margin problem.
- **Three sub-categories lose money:** Tables, Bookcases, and Supplies. Tables lose the most, and they carry an average discount of roughly 25%.
- **Some states lose money despite decent sales.** Texas, Ohio, Pennsylvania, and Illinois are the weakest, and Colorado and Arizona also show losses. Discounting and product mix in those states are worth reviewing.
- **Discounts don't hurt every product equally.** Tables are heavily discounted and lose money. Binders are also heavily discounted but stay profitable, so discounts should be set per sub-category rather than across the board.

## Tools
Power BI Desktop, Power Query (M), DAX

## Data source
[Superstore Dataset on Kaggle]([PASTE-THE-KAGGLE-LINK-HERE](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final))

## How to open
Download `Sales Performance Dashboard.pbix` and open it in Power BI Desktop (Windows).
