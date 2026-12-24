# 02. SQL for Data Analytics

## Why SQL matters
SQL retrieves and summarizes data stored in relational databases. Analysts use it to answer questions close to the source.

## Core topics
- Tables, rows, columns, primary keys and foreign keys.
- Relational concepts, joins and one-to-many relationships.
- `SELECT`, aliases, `DISTINCT`, `WHERE`, `ORDER BY`, `LIMIT`.
- Filters: `IN`, `BETWEEN`, `LIKE`, `IS NULL`.
- Aggregations: `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`.
- `GROUP BY` and `HAVING`.
- Joins: `INNER`, `LEFT`, `RIGHT` and self joins.
- `CASE WHEN`, subqueries, CTEs and views.
- Date/string functions and NULL handling.
- Window functions: `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `LAG`, `LEAD`, running totals.
- Basic data modification concepts; practice on a test database.

## Query-building process
1. State the business question.
2. Identify the required tables and join keys.
3. Decide the row-level or group-level grain.
4. Filter rows, join tables and aggregate.
5. Validate row counts and totals against a simple query.
6. Format and comment the final SQL.

## Practice questions
- Which products generate the highest revenue?
- What is monthly revenue by product category?
- Which customers have not ordered recently?
- Rank products within each category.
- Compare this month’s sales with the previous month.

## Deliverable
A folder of readable SQL scripts with comments, sample outputs and explanations of the business questions.

## Self-check
Understand why joins can duplicate rows, why NULL differs from zero, and when to use WHERE versus HAVING.
