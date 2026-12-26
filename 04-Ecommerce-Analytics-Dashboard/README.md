# 04 — E-commerce Analytics Dashboard (Blueprint)

> **Status:** Documentation & DAX template complete. **`.pbix` file and real screenshots pending Power BI Desktop build.**

## 1. Business Objectives
- Analyze gross merchandise value (GMV), conversion funnel, repeat purchase rate, and shipping performance.
- Track RFM customer segments (Champions, Loyal, At Risk, Hibernating) and product return rates.
- Evaluate delivery delays vs. customer review scores.

## 2. Recommended Public Dataset
- **Olist Brazilian E-Commerce Public Dataset** (Kaggle) — orders, items, payments, reviews, customers, products, sellers.

## 3. KPI Definitions
- **GMV:** Sum of `Price + Freight` on delivered orders
- **Repeat Customer Rate %:** `Customers with >1 order / Total unique customers`
- **On-Time Delivery Rate %:** `Orders delivered <= Estimated date / Delivered orders`
- **Average Review Score:** Mean customer rating (1–5)
- **Cancellation / Return Rate %:** `Canceled or unavailable orders / Total orders`

## 4. Star-Schema Data Model
- **Fact Tables:** `FactOrderItems`, `FactPayments`, `FactReviews`
- **Dimension Tables:** `DimDate`, `DimCustomer` (`customer_unique_id` for true repeat logic!), `DimProduct`, `DimSeller`

## 5. Power Query Transformations
1. Filter valid timestamps and calculate `DeliveryDays = DeliveredDate - PurchaseDate` and `DelayDays = DeliveredDate - EstimatedDate`.
2. Join English category translation lookup onto `DimProduct`.
3. Deduplicate multi-installment payments carefully before rolling up to order grain so GMV is never double-counted.

## 6. DAX Measures

```dax
GMV = SUMX(FactOrderItems, FactOrderItems[Price] + FactOrderItems[FreightValue])

Total Orders = DISTINCTCOUNT(FactOrderItems[OrderID])

Unique Customers = DISTINCTCOUNT(DimCustomer[CustomerUniqueID])

Repeat Customers =
COUNTROWS(
    FILTER(
        VALUES(DimCustomer[CustomerUniqueID]),
        CALCULATE(DISTINCTCOUNT(FactOrderItems[OrderID])) > 1
    )
)

Repeat Customer Rate % =
DIVIDE([Repeat Customers], [Unique Customers], 0)

On-Time Delivery Rate % =
DIVIDE(
    CALCULATE(DISTINCTCOUNT(FactOrderItems[OrderID]), FactOrderItems[DelayDays] <= 0),
    [Total Orders],
    0
)
```

## 7. Business Insights
*To be populated after building the report in Power BI Desktop.*

## 8. Deliverables Checklist
- [ ] `dashboard.pbix` exported
- [ ] `screenshots/01-ecommerce-kpis.png`
- [ ] `screenshots/02-rfm-retention.png`
- [ ] `screenshots/03-logistics-reviews.png`
- [ ] Verified insights written from actual visuals
