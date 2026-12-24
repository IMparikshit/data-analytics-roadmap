# 08. Power BI and DAX

## Power BI workflow
- Connect to Excel, CSV and database sources.
- Use Power Query to clean and transform data.
- Build a data model with fact and dimension tables.
- Prefer a star schema where appropriate.
- Define relationships and check filter direction.
- Create report pages, slicers, drill-through and tooltips.
- Validate totals against the source and publish responsibly.

## Data modeling concepts
A fact table stores events or measurable transactions. Dimension tables describe entities such as Date, Product, Customer or Region. Define table grain before creating relationships; avoid ambiguous many-to-many relationships unless justified.

## DAX essentials
- Measures versus calculated columns.
- `SUM`, `AVERAGE`, `COUNTROWS`, `DISTINCTCOUNT`.
- `DIVIDE` for safe division.
- `CALCULATE` and filter context.
- `FILTER`, `ALL`, `REMOVEFILTERS`.
- `RELATED` and iterator functions such as `SUMX`.
- Date tables and time-intelligence patterns.

## Example measures
```dax
Total Sales = SUM(Orders[Sales])

Total Profit = SUM(Orders[Profit])

Order Count = DISTINCTCOUNT(Orders[Order ID])

Profit Margin = DIVIDE([Total Profit], [Total Sales])

Average Order Value = DIVIDE([Total Sales], [Order Count])
```

Replace table and column names to match your model. Mark a proper date table before using time-intelligence functions.

## Dashboard design checklist
- Put the most decision-relevant KPIs first.
- Use consistent number formats and titles.
- Keep slicers understandable and test interactions.
- Avoid unnecessary visuals and excessive colors.
- Add a short insight or action on each page.
- Check totals, blanks, filters and mobile/readability needs.

## Deliverable
A multi-page interactive Power BI report with a documented model, reusable measures and clear business insights.
