# 02_04e: Working with Missing Data in Pandas

## Overview
This notebook demonstrates various techniques for handling missing data (NaN values) in pandas DataFrames, including detection, filling, and removal methods.

## Key Concepts

### 1. Creating Missing Data
- Uses `np.nan` to introduce missing values at specific positions
- Demonstrates missing values in different columns and rows

### 2. Detecting Missing Data
- **`isnull()`**: Returns DataFrame with True where values are NaN
- **`notnull()`**: Returns DataFrame with True where values are NOT NaN
- **Boolean indexing**: `pd.isnull(ranking_df['age'])` - Creates boolean series for filtering

### 3. Filling Missing Values
- **`fillna(0)`**: Replaces all NaN values with 0
- **`fillna(method='pad')`**: Forward fill - fills NaN with previous value (deprecated, use `ffill()`)
- **`fillna(method='bfill')`**: Backward fill - fills NaN with next value (deprecated, use `bfill()`)
- **`interpolate(method='linear')`**: Interpolates missing values using linear interpolation

### 4. Removing Missing Data
- **`dropna()`**: Removes rows with ANY missing values
- **`dropna(how='all')`**: Removes rows where ALL values are missing
- **`dropna(axis=1)`**: Removes columns with missing values
- **`dropna(axis=0)`**: Removes rows with missing values (default)

## Code Breakdown

```python
# Create DataFrame with missing values
ranking_df.iloc[2:5,1]= np.nan  # Missing in 'age' column
ranking_df.iloc[3:6,3]= np.nan  # Missing in 'rank' column
ranking_df.iloc[3,:]= np.nan    # Entire row 3 is missing
```

## Important Notes
- **Deprecation Warning**: `fillna(method='pad')` and `fillna(method='bfill')` are deprecated
  - Use `ffill()` instead of `fillna(method='pad')`
  - Use `bfill()` instead of `fillna(method='bfill')`
- **Interpolation Warning**: `interpolate()` with object dtype is deprecated
  - Use `infer_objects(copy=False)` before interpolating
- `dropna()` by default removes rows (axis=0)
- `how='all'` only removes rows/columns where ALL values are NaN

## Use Cases
- Data cleaning and preprocessing
- Handling incomplete datasets
- Time series data interpolation
- Removing incomplete records

## Best Practices
- Always check for missing data before analysis
- Choose appropriate filling strategy based on data context
- Consider the impact of dropping rows/columns on analysis
- Use interpolation for time series or ordered data

