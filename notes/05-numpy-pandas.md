# 05. NumPy and Pandas

## NumPy
NumPy provides efficient numerical arrays and vectorized calculations.
- Arrays, dimensions, shape, dtype and indexing.
- Slicing, reshaping and filtering.
- Vectorized arithmetic and broadcasting.
- Aggregations such as `sum`, `mean`, `min`, `max` and `std`.
- Random number generation for reproducible practice.

## Pandas
Pandas is widely used to work with tabular data.
- `Series` and `DataFrame`.
- Load files with `read_csv` and `read_excel`.
- Inspect using `head`, `info`, `describe`, `shape` and `dtypes`.
- Select rows/columns with `loc` and `iloc`.
- Filter, sort and create calculated columns.
- Handle missing values with `isna`, `fillna` and `dropna`.
- Remove duplicates and standardize text.
- Convert types and parse dates.
- Combine data using `merge`, `join` and `concat`.
- Summarize using `groupby`, `agg`, `pivot_table`.
- Export results with `to_csv` and `to_excel`.

## Example workflow
```python
import pandas as pd

df = pd.read_csv("orders.csv")
print(df.shape)
print(df.info())
print(df.isna().sum())

df = df.drop_duplicates()
df["order_date"] = pd.to_datetime(df["order_date"], errors="coerce")
summary = df.groupby("category", as_index=False)["sales"].sum()
summary = summary.sort_values("sales", ascending=False)
summary.to_csv("sales_by_category.csv", index=False)
```

Adapt column names to the dataset. Do not assume every dataset contains `category`, `sales` or `order_date`.

## Deliverable
A notebook that imports a dataset, inspects it, transforms it, groups it and exports a documented summary.
