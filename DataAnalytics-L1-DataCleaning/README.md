# Data Cleaning – Cafe Sales Dataset

## Oasis Infobyte Data Analytics Internship
**Level 1 – Task 3: Data Cleaning**

## Project Overview

This project focuses on transforming a raw and inconsistent Cafe Sales dataset into a structured, reliable, and analysis-ready dataset using Python. Various data cleaning techniques were implemented to handle missing values, validate transactions, standardize formats, correct data types, and detect outliers while maximizing data retention.

## Project Objectives

- Identify missing, invalid, and inconsistent values.
- Recover missing numerical values using business logic.
- Identify and handle duplicate records.
- Standardize categorical values and date formats.
- Correct inappropriate data types.
- Detect and evaluate outliers using the IQR method.
- Compare data quality before and after cleaning.
- Export the cleaned dataset for further analysis.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## Dataset Description

The original Cafe Sales dataset contains 10,000 transaction records and 8 columns.

| Column | Description |
|---|---|
| Transaction ID | Unique transaction identifier |
| Item | Product purchased |
| Quantity | Number of units purchased |
| Price Per Unit | Price of an individual product |
| Total Spent | Total transaction amount |
| Payment Method | Mode of payment |
| Location | In-store or takeaway |
| Transaction Date | Date of purchase |

## Data Cleaning Workflow

### 1. Initial Data Quality Assessment

- Examined dataset dimensions, structure, and data types.
- Identified missing values and invalid placeholders.
- Examined duplicate records and numerical inconsistencies.

### 2. Missing Value Treatment

Missing numerical values were recovered using the following transaction relationships:

- Quantity = Total Spent / Price Per Unit
- Price Per Unit = Total Spent / Quantity
- Total Spent = Quantity × Price Per Unit

Missing categorical values were replaced with "Not Recorded" to preserve records without introducing fabricated information.

Records containing unresolved essential numerical values or transaction dates were removed.

### 3. Duplicate Handling

- Checked for duplicate records.
- Checked for duplicate transaction identifiers.
- Confirmed that no duplicate records remained.

### 4. Data Standardization and Type Correction

- Removed unnecessary whitespace.
- Standardized categorical text formatting.
- Converted transaction identifiers and categorical columns to string.
- Converted Quantity to integer.
- Converted monetary columns to float.
- Converted Transaction Date to datetime.

### 5. Business Rule Validation

- Checked for non-positive numerical values.
- Validated integer quantities.
- Verified that Total Spent equals Quantity multiplied by Price Per Unit.
- Confirmed that no inconsistent transactions remained.

### 6. Outlier Detection and Treatment

The Interquartile Range (IQR) method was used to identify statistical outliers.

| Column | Outliers | Percentage |
|---|---:|---:|
| Quantity | 0 | 0.00% |
| Price Per Unit | 0 | 0.00% |
| Total Spent | 258 | 2.72% |

All 258 outliers represented transaction amounts of 25.0 and satisfied the transaction business rules. Therefore, these records were retained rather than removed or capped.

## Missing Values: Before vs. After Cleaning

| Column | Before Treatment | After Cleaning |
|---|---:|---:|
| Transaction ID | 0 | 0 |
| Item | 969 | 0 |
| Quantity | 479 | 0 |
| Price Per Unit | 533 | 0 |
| Total Spent | 502 | 0 |
| Payment Method | 3178 | 0 |
| Location | 3961 | 0 |
| Transaction Date | 460 | 0 |

The before-treatment counts include missing values identified after invalid placeholders were standardized.

## Final Results

| Metric | Result |
|---|---:|
| Original Records | 10,000 |
| Cleaned Records | 9,485 |
| Records Removed | 515 |
| Data Retention | 94.85% |
| Data Removed | 5.15% |
| Remaining Null Values | 0 |
| Duplicate Records | 0 |
| Duplicate Transaction IDs | 0 |
| Inconsistent Transactions | 0 |
| Valid Outliers Retained | 258 |

## Data Visualizations

- Missing Values Before and After Cleaning – Bar Chart
- Numerical Outlier Detection – Box Plots
- Data Retention After Cleaning – Donut Chart

These visualizations demonstrate improvements in data quality, numerical distributions, and record retention.

## Conclusion

The project successfully transformed 10,000 raw transaction records into 9,485 cleaned records, achieving a data retention rate of 94.85%.

The final dataset contains zero null values, duplicate records, or inconsistent transactions under the implemented validation rules. Valid statistical outliers were preserved to maintain data integrity.

Categorical values labelled "Not Recorded" still represent unavailable information and should be considered during further analysis.

## Author

**Kotra Sahithi**

