# 06. Data Cleaning and Exploratory Data Analysis (EDA)

## Objective
Turn raw data into a trustworthy analysis dataset and understand its main patterns before building conclusions or models.

## Data quality checks
- Structure: row count, column names, data types and grain.
- Completeness: missing values and blank strings.
- Uniqueness: duplicate rows and duplicate business keys.
- Validity: impossible dates, negative quantities where invalid, inconsistent categories.
- Consistency: spelling, units, currencies, time zones and formats.
- Accuracy: compare selected records with a trusted source where possible.

## Cleaning workflow
1. Preserve the raw file and create a working copy.
2. Document what one row represents.
3. Profile columns and quantify quality issues.
4. Decide how to handle missing values based on context; do not blindly replace with zero.
5. Investigate duplicates before removing them.
6. Standardize labels, types, dates and units.
7. Check outliers; correct only when evidence supports correction.
8. Record every transformation and validate row counts/totals.

## EDA
- Univariate analysis: distributions and summary statistics.
- Bivariate analysis: relationships between two variables.
- Multivariate analysis: interactions across several variables.
- Segment by time, geography, product, customer or other relevant dimensions.
- Use histograms, box plots, bar charts, line charts and scatter plots appropriately.

## Questions to ask
What changed over time? Which groups differ? Are there seasonal patterns? Which values are unusual? What data limitations could affect the answer?

## Deliverable
A reproducible cleaning notebook, a data dictionary, a quality-check summary and an EDA report.
