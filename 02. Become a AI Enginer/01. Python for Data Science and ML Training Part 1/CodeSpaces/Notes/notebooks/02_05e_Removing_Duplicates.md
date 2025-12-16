# 02_05e: Removing Duplicates

## Overview
This notebook demonstrates how to identify and remove duplicate rows from pandas DataFrames using the `duplicated()` and `drop_duplicates()` methods.

## Key Concepts

### 1. Creating Data with Duplicates
- Creates a DataFrame with intentionally duplicate rows
- Shows how pandas handles duplicate data

### 2. Identifying Duplicates
- **`duplicated()`**: Returns a boolean Series indicating which rows are duplicates
  - Returns `True` for duplicate rows (except the first occurrence)
  - Returns `False` for unique rows and the first occurrence of duplicates

### 3. Removing Duplicates
- **`drop_duplicates()`**: Removes duplicate rows, keeping the first occurrence
- **`drop_duplicates(['column_name'])`**: Removes duplicates based on specific column(s)
  - Only considers the specified column(s) when identifying duplicates
  - Useful when you want to keep unique values in a specific column

## Code Breakdown

```python
# Create DataFrame with duplicates
DF_obj = DataFrame({
    'column 1': [1,1,2,2,3,3,3],
    'column 2': ['a', 'a', 'b', 'b', 'c', 'c', 'c'],
    'column 3': ['A', 'A', 'B', 'B', 'C', 'C', 'C']
})

# Check for duplicates
DF_obj.duplicated()  # Returns boolean Series

# Remove all duplicates (keeps first occurrence)
DF_obj.drop_duplicates()

# Remove duplicates based on specific column
DF_obj.drop_duplicates(['column 3'])
```

## Important Notes
- `duplicated()` marks all duplicates as True EXCEPT the first occurrence
- `drop_duplicates()` keeps the FIRST occurrence by default
- When using `drop_duplicates(['column'])`, only that column is considered
- The original DataFrame is NOT modified unless you use `inplace=True`

## Use Cases
- Data cleaning - removing duplicate records
- Ensuring unique entries in specific columns
- Data deduplication
- Preparing data for analysis where duplicates would skew results

## Parameters
- `keep='first'` (default): Keep first occurrence
- `keep='last'`: Keep last occurrence
- `keep=False`: Remove all duplicates
- `subset=['col1', 'col2']`: Consider only specified columns
- `inplace=True`: Modify DataFrame in place

