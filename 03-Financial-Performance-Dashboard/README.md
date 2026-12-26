# 03 — Financial Performance Dashboard (Blueprint)

> **Status:** Documentation & DAX template complete. **`.pbix` file and real screenshots pending Power BI Desktop build.**

## 1. Business Objectives
- Compare Actual vs. Budget revenue, COGS, OpEx, EBITDA, and Net Income.
- Track variance (`$`) and variance (`%`) across departments, quarters, and fiscal years.
- Highlight cash-flow health and expense overrun categories.

## 2. KPI Definitions
- **Gross Profit:** `Revenue - COGS`
- **Gross Margin %:** `Gross Profit / Revenue`
- **EBITDA:** `Gross Profit - Operating Expenses`
- **Budget Variance:** `Actual - Budget`
- **Budget Variance %:** `(Actual - Budget) / Budget`

## 3. Star-Schema Data Model
- **Fact Tables:** `FactActuals`, `FactBudget` (linked to shared `DimDate`, `DimAccount`, `DimDepartment` — avoid direct Fact-to-Fact relationships).
- **Dimension Tables:** `DimDate`, `DimAccount` (with Account Type & P&L Sort Order), `DimDepartment`.

## 4. Power Query Transformations
1. Unpivot monthly budget columns (`Jan`–`Dec`) into normalized `Month`, `Amount` rows.
2. Standardize sign conventions (expenses positive, mapped by `DimAccount[Sign]` for P&L rollups).
3. Enforce consistent account codes to join Actuals and Budget cleanly through `DimAccount`.

## 5. DAX Measures

```dax
Actual Amount = SUM(FactActuals[Amount])
Budget Amount = SUM(FactBudget[Amount])
Variance = [Actual Amount] - [Budget Amount]
Variance % = DIVIDE([Variance], [Budget Amount], 0)

Revenue Actual =
CALCULATE([Actual Amount], DimAccount[Category] = "Revenue")

COGS Actual =
CALCULATE([Actual Amount], DimAccount[Category] = "COGS")

Gross Profit = [Revenue Actual] - [COGS Actual]
Gross Margin % = DIVIDE([Gross Profit], [Revenue Actual], 0)
```

## 6. Business Insights
*To be populated after building the report in Power BI Desktop.*

## 7. Deliverables Checklist
- [ ] `dashboard.pbix` exported
- [ ] `screenshots/01-pl-summary.png`
- [ ] `screenshots/02-budget-variance.png`
- [ ] Verified insights written from actual visuals
