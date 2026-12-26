# 01 — Sales & Revenue Dashboard (Blueprint)

> **Status:** Documentation & DAX template complete. **`.pbix` file and real screenshots pending Power BI Desktop build.**

## 1. Business Objectives
- Track revenue, profit, gross margin, and order volume across regions, categories, and sales channels.
- Compare current-period performance against prior year (YoY) and prior month (MoM).
- Identify top/bottom products, discount leakage, and seasonal demand peaks.

## 2. Recommended Public Dataset
- **Sample Superstore Sales** (Tableau Public / Kaggle) — orders, dates, regions, segments, categories, sales, quantity, discount, profit.

## 3. KPI Definitions

| KPI | Business Definition | Target / Direction |
| :--- | :--- | :--- |
| Total Revenue | Sum of net sales across completed orders | Higher is better |
| Total Profit | Sum of operating profit after discounts | Higher is better |
| Profit Margin (%) | `Total Profit / Total Revenue` | Higher is better |
| Average Order Value (AOV) | `Total Revenue / Distinct Order Count` | Higher is better |
| YoY Revenue Growth (%) | `(Revenue - Prior Year Revenue) / Prior Year Revenue` | Positive growth |
| Discount Rate (%) | Average discount applied weighted by sales | Monitor leakage |

## 4. Star-Schema Data Model
- **Fact Table:** `FactSales` (`OrderID`, `OrderDateKey`, `ShipDateKey`, `CustomerKey`, `ProductKey`, `RegionKey`, `Quantity`, `Sales`, `Discount`, `Profit`)
- **Dimension Tables:**
  - `DimDate` (continuous calendar generated in DAX/Power Query, marked as Date Table)
  - `DimCustomer` (`CustomerKey`, `CustomerName`, `Segment`)
  - `DimProduct` (`ProductKey`, `Category`, `SubCategory`, `ProductName`)
  - `DimRegion` (`RegionKey`, `Country`, `Region`, `State`, `City`)
- **Relationships:** All `1:*`, single-direction filtering from Dimensions → `FactSales`.

## 5. Power Query Transformations
1. Promote headers and enforce strict data types (`date`, `currency`, `whole number`, `text`).
2. Trim whitespace and standardize casing on `Category`, `Segment`, and `Region`.
3. Remove exact duplicate `OrderID` + `ProductKey` rows after logging count.
4. Check for negative quantities/sales and document whether they represent returns.
5. Split fact and dimension tables using reference queries and disable load on staging queries.

## 6. DAX Measures (`_Measures` Table)

```dax
Total Revenue = SUM(FactSales[Sales])

Total Profit = SUM(FactSales[Profit])

Profit Margin % =
DIVIDE([Total Profit], [Total Revenue], 0)

Total Orders =
DISTINCTCOUNT(FactSales[OrderID])

AOV =
DIVIDE([Total Revenue], [Total Orders], 0)

Revenue PY =
CALCULATE([Total Revenue], SAMEPERIODLASTYEAR(DimDate[Date]))

Revenue YoY % =
DIVIDE([Total Revenue] - [Revenue PY], [Revenue PY], 0)

Revenue YTD =
TOTALYTD([Total Revenue], DimDate[Date])

Top 10 Product Revenue =
CALCULATE(
    [Total Revenue],
    TOPN(10, ALL(DimProduct[ProductName]), [Total Revenue], DESC)
)
```

## 7. Planned Report Pages
1. **Executive Summary:** KPI cards, monthly revenue vs. profit trend, YoY variance, regional map/bar.
2. **Product & Discount Analysis:** Category/sub-category matrix, discount vs. profit scatter plot.
3. **Customer Segment View:** Segment contribution, top customers, cohort retention table.

## 8. Business Insights
*To be populated after loading the real dataset and building the report in Power BI Desktop.*

## 9. Deliverables Checklist
- [ ] `dashboard.pbix` exported
- [ ] `screenshots/01-executive-summary.png`
- [ ] `screenshots/02-product-discounts.png`
- [ ] `screenshots/03-customer-segments.png`
- [ ] Verified insights written from actual visuals
