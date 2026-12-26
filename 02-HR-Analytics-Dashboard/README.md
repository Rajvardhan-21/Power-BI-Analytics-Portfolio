# 02 — HR Analytics Dashboard (Blueprint)

> **Status:** Documentation & DAX template complete. **`.pbix` file and real screenshots pending Power BI Desktop build.**

## 1. Business Objectives
- Monitor headcount, hiring velocity, turnover/attrition rate, and workforce diversity.
- Identify departments, roles, tenure bands, and overtime groups with elevated attrition risk.
- Support retention planning and compensation benchmarking.

## 2. Recommended Public Dataset
- **IBM HR Analytics Employee Attrition & Performance** (Kaggle / IBM sample dataset).

## 3. KPI Definitions

| KPI | Definition |
| :--- | :--- |
| Total Employees | Count of employee records in scope |
| Attrition Count | Count of employees with `Attrition = "Yes"` |
| Attrition Rate (%) | `Attrition Count / Total Employees` |
| Active Headcount | `Total Employees - Attrition Count` |
| Average Monthly Income | Mean monthly salary |
| Average Tenure (Years) | Mean `YearsAtCompany` |

## 4. Star-Schema Data Model
- **Fact Table:** `FactEmployees` (`EmployeeID`, `DeptKey`, `RoleKey`, `EduKey`, `AttritionFlag`, `MonthlyIncome`, `Age`, `YearsAtCompany`, `OverTimeFlag`, `JobSatisfaction`)
- **Dimension Tables:** `DimDepartment`, `DimJobRole`, `DimEducation`, `DimAgeBand`, `DimTenureBand`

## 5. Power Query Transformations
1. Convert `Attrition` and `OverTime` text flags (`Yes`/`No`) to binary integers (`1`/`0`) alongside readable labels.
2. Create age buckets (`18–25`, `26–35`, `36–45`, `46–55`, `56+`) and tenure buckets (`<1`, `1–3`, `4–6`, `7–10`, `10+` years).
3. Map numeric satisfaction codes (`1–4`) to descriptive labels (`Low`, `Medium`, `High`, `Very High`).
4. Remove constant columns (e.g., `EmployeeCount`, `StandardHours`, `Over18`).

## 6. DAX Measures

```dax
Total Employees = COUNTROWS(FactEmployees)

Attrition Count =
CALCULATE(COUNTROWS(FactEmployees), FactEmployees[AttritionFlag] = 1)

Active Employees =
[Total Employees] - [Attrition Count]

Attrition Rate % =
DIVIDE([Attrition Count], [Total Employees], 0)

Avg Monthly Income =
AVERAGE(FactEmployees[MonthlyIncome])

Overtime Attrition Rate % =
CALCULATE([Attrition Rate %], FactEmployees[OverTimeFlag] = 1)
```

## 7. Business Insights
*To be populated after building the report on the actual dataset in Power BI Desktop.*

## 8. Deliverables Checklist
- [ ] `dashboard.pbix` exported
- [ ] `screenshots/01-workforce-overview.png`
- [ ] `screenshots/02-attrition-drivers.png`
- [ ] Verified insights written from actual visuals
