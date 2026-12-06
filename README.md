# Global Superstore — Executive Sales & Profitability Dashboard

A Power BI dashboard for a US retailer, built to answer one simple question for management:

> **Sales are growing, but where is the profit actually coming from — and what is losing money?**

Built with **Power BI Desktop only** — no Excel, Python, or SQL.

## Dashboard Preview

Add your screenshots to a `screenshot/` folder and they will show here:

![Executive Overview](screenshot/executive-overview.webp)
![Time & Trends](screenshot/time-and-trends.webp)
![Product & Customer](screenshot/product-and-customer.webp)

## Key Results

| KPI | Value |
|---|---|
| Total Sales | $2,297,201 |
| Total Profit | $286,397 |
| Profit Margin | 12.47% |
| Total Orders | 5,009 |
| Avg Order Value | $459 |
| Total Quantity Sold | 37,873 |

Period: **3 Jan 2015 – 30 Dec 2018**

## Key Insights

- **Growth is real, but 2016 dipped first:** Sales were $484,247 in 2015, $470,533 in 2016 (-2.8%), then $609,206 in 2017 (+29.5%) and $733,215 in 2018 (+20.4%).
- **Technology drives profit:** Technology $836,154 sales / $145,455 profit, Office Supplies $719,047 / $122,491, Furniture $742,000 sales but only $18,451 profit.
- **Tables lose money:** Tables -$17,725 profit, Bookcases -$3,473, Supplies -$1,189. Copiers have the highest margin among the large sub-categories at 37.2%, Labels 44.4% and Paper 43.4%.
- **1,871 order lines lose money:** Those lines total -$156,131 in profit, on $468,707 of sales.
- **West is the top region:** West $725,458, East $678,781, Central $501,240, South $391,722.
- **Consumer is the top segment:** Consumer $1,161,401, Corporate $706,146, Home Office $429,653.
- **Top state:** California $457,688, followed by New York $310,876 and Texas $170,188.
- **Top product:** Canon imageCLASS 2200 Advanced Copier — $61,600 in sales.

## Dashboard Pages

### Page 1 — Executive Overview
- KPI cards: Total Sales, Total Profit, Sales YTD, YoY Growth %
- Slicers: Year, Category, Region
- Total Sales and Sales PY by MonthsYears (Jan 2015 – Dec 2018, in calendar order)
- Sales by Category, Region, and Segment

### Page 2 — Time & Trends
- Slicers: Year, Category
- Total Sales and Sales PY by Year
- Year table: Total Sales, Sales PY, YoY Growth % — 2016 -2.8%, 2017 +29.5%, 2018 +20.4%
- Sales YTD by MonthsYears — resets every January, $733,215 by Dec 2018
- Total Sales by MonthsYears — November–December peaks

### Page 3 — Product & Customer
- Slicers: Year, Category
- Sub-Category matrix: Total Sales, Total Profit, Profit Margin %, sorted by Total Profit — Tables at the bottom at -$17,725
- Top 10 Products by Total Sales
- Total Sales and Total Profit by Category
- Total Sales by Segment and by Region
- Cards: Total Profit $286,397, Loss-Making Sales $468,707

### Product Detail — Drillthrough page (hidden)
- Right-click a Sub-Category on Page 3 > Drill through > Product Detail
- Cards, a Product Name table, and a monthly Total Sales line for that sub-category only
- Example: Tables shows Total Sales $206,966, Total Profit -$17,725, Profit Margin -8.6%

## Dataset

`Superstore_Sales.csv` — public Sample Superstore dataset, 9,994 clean rows, 21 columns, US retail 2015–2018.

Source: `leonism/sample-superstore` on GitHub, `data/superstore.csv`.

| Column | Description |
|---|---|
| Row ID | Row number in the source file |
| Order ID | Unique order ID, e.g. CA-2015-100006 |
| Order Date | Order date, 2015-01-03 to 2018-12-30 |
| Ship Date | Ship date |
| Ship Mode | Standard Class / Second Class / First Class / Same Day |
| Customer ID | Unique customer ID |
| Customer Name | Customer name |
| Segment | Consumer / Corporate / Home Office |
| Country | United States |
| City | City, e.g. Los Angeles, New York City |
| State | State, e.g. California, New York, Texas |
| Postal Code | Postal code — used to join Dim_Geography to Fact_Sales |
| Region | West / East / Central / South |
| Product ID | Unique product ID |
| Category | Furniture / Office Supplies / Technology |
| Sub-Category | 17 sub-categories, e.g. Tables, Phones, Chairs |
| Product Name | Product name |
| Sales | Sales amount ($) |
| Quantity | Units sold per order line |
| Discount | Discount applied |
| Profit | Profit amount ($) |

## How It Was Built

### 1. Power Query — Clean
- Imported the CSV with Get Data > Text/CSV
- **Dates:** the file is US MM/DD/YYYY. Changed Order Date and Ship Date with Change Type > Using Locale > Date, English (United States). With the wrong locale, dates with day > 12 error, and other dates get day/month swapped.
- Removed 806 junk rows with no Order Date, leaving **9,994 clean rows**
- Removed duplicates on Row ID
- Split the cleaned query by Reference (not Duplicate) into:
  - `Fact_Sales` — Order ID, Order Date, Customer ID, Product ID, Postal Code, Sales, Quantity, Discount, Profit
  - `Dim_Customer` — Customer ID, Customer Name, Segment
  - `Dim_Product` — Product ID, Product Name, Category, Sub-Category
  - `Dim_Geography` — Postal Code, City, State, Region, Country

### 2. Data Model — Star Schema
- `Calendar[Date]` → `Fact_Sales[Order Date]`, 1 to *, marked as a date table
- `Dim_Customer[Customer ID]` → `Fact_Sales[Customer ID]`, 1 to *
- `Dim_Product[Product ID]` → `Fact_Sales[Product ID]`, 1 to *
- `Dim_Geography[Postal Code]` → `Fact_Sales[Postal Code]`, 1 to *
  - Dim_Geography has one duplicate Postal Code (92024, Encinitas and San Diego, California), so Remove Duplicates on Postal Code in Dim_Geography only — never in Fact_Sales
  - 11 Burlington, Vermont orders have no Postal Code, so that row is removed from Dim_Geography (Power BI does not allow blank on the one side). Those $8,929 of sales show as (Blank) for Region.

Calendar table, 2015–2018:

```dax
Calendar = CALENDAR(DATE(2015,1,1), DATE(2018,12,31))
```

Added columns with `YEAR()`, `MONTH()`, and `FORMAT()`:
- `Year = YEAR('Calendar'[Date])`
- `MonthsNo = MONTH('Calendar'[Date])`
- `MonthsName = FORMAT('Calendar'[Date], "mmmm")`
- `MonthsYears = FORMAT('Calendar'[Date], "mmmm yyyy")`
- `MonthYearSort = YEAR('Calendar'[Date]) * 100 + MONTH('Calendar'[Date])`
- `Quarter = "Q" & FORMAT('Calendar'[Date], "Q")`

`MonthsYears` is sorted by `MonthYearSort` (Sort by Column), so charts show Jan 2015 – Dec 2018 in calendar order. The chart's own Sort axis is also set to MonthsYears ascending — the chart sort overrides Sort by Column.

### 3. DAX Measures
```dax
Total Sales = SUM(Fact_Sales[Sales])
Total Profit = SUM(Fact_Sales[Profit])
Total Orders = DISTINCTCOUNT(Fact_Sales[Order ID])
Avg Order Value = DIVIDE([Total Sales], [Total Orders])
Profit Margin % = DIVIDE([Total Profit], [Total Sales])
Sales YTD = TOTALYTD([Total Sales], 'Calendar'[Date])
Sales PY = CALCULATE([Total Sales], SAMEPERIODLASTYEAR('Calendar'[Date]))
YoY Growth % = DIVIDE([Total Sales] - [Sales PY], [Sales PY])
Loss-Making Sales = CALCULATE([Total Sales], Fact_Sales[Profit] < 0)
```

Formatting: currency measures as Currency, $ English (United States), 0 decimals. Profit Margin % and YoY Growth % as Percentage. Do not use `FORMAT()` in DAX for currency — it turns numbers into text and breaks charts.

YoY Growth % is only meaningful for a single year selected. With more than one year selected, Sales PY includes a blank 2014, so the total-row YoY is misleading.

## How to Use

1. Download / clone this repository.
2. Open `Superstore_Sales_Dashboard.pbix` in Power BI Desktop.
3. Use the slicers to filter by Year and Category.
4. Click any bar, region, or category to cross-filter the whole page.
5. On Page 3, right-click a Sub-Category (for example Tables) > Drill through > Product Detail, then use the Back button to return.
6. To refresh with new data, replace `Superstore_Sales.csv` and click Refresh in Power BI Desktop.

No other tool is required to open or explore this dashboard.

## Project Structure

```
superstore-sales-dashboard/
├── README.md
├── Superstore_Sales_Dashboard.pbix
├── Superstore_Sales.csv
└── screenshot/
    ├── executive-overview.webp
    ├── time-and-trends.webp
    └── product-and-customer.webp
```

## Skills Demonstrated

- Power Query: cleaning, locale-aware date types, Reference queries, star schema
- Data Modelling: star schema, one-to-many relationships, Calendar table marked as a date table
- DAX: `CALCULATE`, `TOTALYTD`, `SAMEPERIODLASTYEAR`, `DIVIDE`, `DISTINCTCOUNT`, `SUM`
- Dashboard Design: KPI cards, slicers, time intelligence, Top N, drillthrough, sorting months correctly
- Business Analysis: finding loss-making products, regional and segment performance, year-over-year growth

## Note

Global Superstore is a public sample dataset, used for learning and portfolio purposes.
#   s u p e r s t o r e - s a l e s - d a s h b o a r d  
 