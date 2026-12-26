# Power BI Analytics Portfolio

Structured Business Intelligence blueprints, KPI definitions, star-schema data models, Power Query transformation steps, and DAX measure libraries designed for **Microsoft Power BI Desktop**.

> **Status Notice (Honesty Guarantee):** Power BI Desktop is not available in this development environment, so **no `.pbix` binaries or dashboard screenshots have been fabricated**. Each project below contains production-ready documentation templates, exact DAX logic, data-modeling schemas, and Power Query checklists ready to populate as soon as each `.pbix` file and genuine screenshot are exported from Power BI Desktop.

---

## Dashboard Roadmap

| # | Dashboard | Business Domain | Documentation | `.pbix` File | Screenshots |
| :-: | :--- | :--- | :---: | :---: | :---: |
| 1 | [Sales & Revenue Dashboard](./01-Sales-and-Revenue-Dashboard/README.md) | Retail / Commercial | Ready | Pending Desktop export | Pending |
| 2 | [HR Analytics Dashboard](./02-HR-Analytics-Dashboard/README.md) | People Analytics | Ready | Pending Desktop export | Pending |
| 3 | [Financial Performance Dashboard](./03-Financial-Performance-Dashboard/README.md) | Finance / FP&A | Ready | Pending Desktop export | Pending |
| 4 | [E-commerce Analytics Dashboard](./04-Ecommerce-Analytics-Dashboard/README.md) | Digital Commerce | Ready | Pending Desktop export | Pending |

---

## Standards Used Across Projects

- **Star-Schema Modeling:** Explicit Fact vs. Dimension tables with single-direction `1:*` filters and a dedicated `DimDate` calendar table.
- **Power Query (M) Hygiene:** Typed columns, deduplication, trimmed/normalized categories, null handling, and query folding awareness.
- **DAX Best Practices:** Explicit measures placed in a `_Measures` table, `DIVIDE()` for safe division, `CALCULATE()` with clean filter context, and time-intelligence functions (`SAMEPERIODLASTYEAR`, `TOTALYTD`).
- **Visual Design:** Consistent **navy blue (`#1E3A8A`)**, **purple (`#6D28D9`)**, **slate (`#334155`)**, and **light grey (`#F8FAFC`)** palette.

## How to Add Completed Dashboards

1. Open Power BI Desktop and build the model using the project's documented schema, Power Query steps, and DAX measures.
2. Save the file as `dashboard.pbix` inside the corresponding project folder (avoid committing sensitive/proprietary data).
3. Export high-resolution PNG screenshots (`1920x1080`) of each report page into `<project>/screenshots/`.
4. Update the status table above and each project's `README.md` with verified insights derived from the actual dataset.

## Author

**Rajvardhan Yadav** · B.Sc. Data Science Student, VSIT Mumbai · [GitHub](https://github.com/Rajvardhan-21) · [LinkedIn](https://www.linkedin.com/in/rajvardhan-yadav-496926370/)
