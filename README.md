<p align="center">
  <img src="images/banner.png" alt="Online Retail Sales Analytics" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI">
  <img src="https://img.shields.io/badge/DAX-C2185B?style=for-the-badge" alt="DAX">
  <img src="https://img.shields.io/badge/Power%20Query-6B7280?style=for-the-badge" alt="Power Query">
</p>

## Dashboard Preview

![Overview page](images/overview.png)

*Page 1 of 3: Overview. The Product and Country pages are in the Dashboard section below.*

## Overview

This project analyses the sales of a UK-based online gift retailer from **December 2010 to December 2011**. The raw data is cleaned in Power Query, loaded into a simple data model, measured with DAX, and presented in a **3-page interactive Power BI dashboard**.

**Questions the dashboard answers**

- How is the business doing overall (revenue, quantity, orders, customers)?
- Which products and countries bring the most revenue?
- How does revenue change month by month, and how big are the orders?
- Which factors are linked with higher revenue?

## Dataset

| Item | Detail |
|---|---|
| Rows and columns | 541,909 rows, 8 columns |
| Columns | InvoiceNo, StockCode, Description, Quantity, InvoiceDate, UnitPrice, CustomerID, Country |
| Period | 01 Dec 2010 to 09 Dec 2011 (December 2011 is a partial month) |
| Countries | 38 |
| Net revenue | 9.73M from 25.9K invoices and 4.37K customers |

Source: [Online Retail dataset, UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/352/online+retail)

## Data Cleaning (Power Query)

| Problem found | Count | How it was handled |
|---|---|---|
| Exact duplicate rows | 5,268 | Removed (Remove Duplicates on all columns) |
| InvoiceNo has letters (C, A) | All rows | Set data type to Text, not Whole Number |
| CustomerID blank | 135,080 | Kept for sales totals, ignored in customer counts |
| Description blank | 1,454 | All had UnitPrice 0, removed by the price filter |
| Cancelled invoices (start with C) | 9,288 | Kept so returns show as negative revenue |
| UnitPrice 0 or negative | 2,517 | Filtered out (free items, bad debt adjustments) |
| Non-product codes (POSTAGE, DOT, M, AMAZONFEE) | 32 codes | Excluded from product visuals with a page filter |
| Spaces and hidden characters | Many | Trim, Clean and Uppercase on text columns |

After cleaning, total net revenue is **9,726,007**, which matches an independent check done outside Power BI.

## Data Model

| Table | Purpose |
|---|---|
| `Retail_sales` (fact) | All cleaned transactions and all DAX measures |
| `DimDate` | Date table 01-12-2010 to 31-12-2011, marked as Date Table. `MonthYear` (for example Nov 2011) is sorted by `MonthYearSort`, because December appears in both 2010 and 2011 |
| `InvoiceSummary` | One row per invoice with its total value and an Order Range band (0-100, 100-250, 250-500, 500-1000, 1000+) |

Relationship: `DimDate[Date]` to `Retail_sales[Date]` (one to many).

## DAX Measures

| Measure | What it tells |
|---|---|
| Total Revenue | Net sales, returns are negative |
| Total Quantity / Total Invoices / Unique Customers | Units, orders and customers |
| Avg Unit Price / Avg Revenue per Invoice | Average price and average order value |
| Revenue Excl Cancelled | Gross sales before returns |
| Previous Month Revenue / Revenue Growth % | Month over month comparison |
| Cumulative Revenue | Running total over time |
| Country % / Revenue All Countries | Share of total revenue by country |
| Top Country Revenue | Best country and its revenue |
| Product Rank | Rank of each product by revenue |
| International Revenue | Sales outside the UK |

<details>
<summary><b>Show the DAX code for the main measures</b></summary>

```dax
Total Revenue = SUMX ( Retail_sales, Retail_sales[Quantity] * Retail_sales[UnitPrice] )

Total Invoices = DISTINCTCOUNT ( Retail_sales[InvoiceNo] )

Avg Revenue per Invoice = DIVIDE ( [Total Revenue], [Total Invoices] )

Revenue Excl Cancelled =
CALCULATE ( [Total Revenue], LEFT ( Retail_sales[InvoiceNo], 1 ) <> "C" )

Previous Month Revenue =
CALCULATE ( [Total Revenue], DATEADD ( DimDate[Date], -1, MONTH ) )

Revenue Growth % =
DIVIDE ( [Total Revenue] - [Previous Month Revenue], [Previous Month Revenue] )

Cumulative Revenue =
CALCULATE (
    [Total Revenue],
    FILTER ( ALL ( DimDate[Date] ), DimDate[Date] <= MAX ( DimDate[Date] ) )
)

Country % =
DIVIDE ( [Total Revenue], CALCULATE ( [Total Revenue], ALL ( Retail_sales[Country] ) ) )

Product Rank =
RANKX ( ALLSELECTED ( Retail_sales[Description] ), [Total Revenue], , DESC, DENSE )

International Revenue =
CALCULATE ( [Total Revenue], Retail_sales[Country] <> "United Kingdom" )
```

</details>

## Dashboard

All three pages share the same header, page navigator and synced filters (Date, Country, Product).

### Page 1: Overview
Shown at the top of this README.

### Page 2: Product Performance
![Product page](images/product.png)

### Page 3: Country Analysis
![Country page](images/country.png)

## Key Insights

- **UK dependence:** the UK brings 8.17M of 9.73M (83.97%). The other 37 countries together bring 1.56M.
- **Seasonal peak:** revenue rises from September and peaks in November 2011 at 1.46M.
- **Growth:** revenue in Nov 2011 is 0.71M higher than in Dec 2010. December 2011 looks low only because the data stops on 9 December.
- **Returns:** gross sales are 10.62M and net sales 9.73M, so about 0.89M was lost to cancellations.
- **Best sellers are cheap items:** most of the top 100 products sell below 7 per unit. Regency Cakestand 3 Tier leads with 164K.
- **Typical order:** most orders are worth 250 to 500. Average order value is 375.52.
- **International leaders:** Netherlands (285K), EIRE (263K), Germany (222K) and France (197K). Netherlands is the top international market in 8 of 13 months.
- **Weekday pattern:** Thursday is the strongest day (2.11M), Sunday the weakest (0.80M), and no invoices are recorded on Saturday.

## Recommendations

1. Grow international sales to lower the dependence on one market.
2. Plan stock and promotions for September to November.
3. Look into the cancellations (about 0.89M of sales).
4. Push the low priced best sellers and review high priced items that sell in small numbers.

## Limitations

- December 2011 has only 9 days of data, so month over month figures for that month are incomplete.
- About 25% of rows have no CustomerID, so customer analysis covers only identified customers.

## How to Use

1. Download the `.pbix` file from this repository and open it in **Power BI Desktop**.
2. If asked, point the data source to the downloaded `Online Retail.xlsx`.
3. Use the Date, Country and Product filters on the right of each page.

## Author

**Naren** | [LinkedIn](https://www.linkedin.com/) | [GitHub](https://github.com/)
