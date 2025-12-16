# 02_06e: Concatenating and Transforming Data

## Overview
This notebook demonstrates various data transformation operations including concatenation, dropping data, adding data, and sorting in pandas.

## Key Concepts

### 1. Concatenating Data
- **`pd.concat([df1, df2], axis=1)`**: Concatenates DataFrames horizontally (side by side)
  - Adds columns from df2 to df1
  - Index alignment matters
- **`pd.concat([df1, df2], axis=0)`**: Concatenates DataFrames vertically (stacked)
  - Adds rows from df2 below df1
  - Column alignment matters

### 2. Dropping Data
- **`drop([0,2])`**: Removes rows with indices 0 and 2
- **`drop([0,2], axis=1)`**: Removes columns with indices 0 and 2
- Original DataFrame is NOT modified (returns new DataFrame)

### 3. Adding Data
- **`DataFrame.join(series)`**: Joins a Series to a DataFrame as a new column
  - Series must have a name attribute
  - Index alignment is important
- **`pd.concat([df, df], ignore_index=False)`**: Concatenates with original indices preserved
- **`pd.concat([df, df], ignore_index=True)`**: Concatenates with new sequential indices

### 4. Sorting Data
- **`sort_values(by=[column], ascending=[False])`**: Sorts DataFrame by specified column(s)
  - `by`: Column name(s) to sort by
  - `ascending`: Boolean or list of booleans for each column
  - `False` = descending order, `True` = ascending order

## Code Breakdown

```python
# Concatenate horizontally
pd.concat([DF_obj, DF_obj_2], axis=1)

# Concatenate vertically
pd.concat([DF_obj, DF_obj_2], axis=0)

# Drop rows
DF_obj.drop([0,2])

# Drop columns
DF_obj.drop([0,2], axis=1)

# Join Series to DataFrame
series_obj = Series(np.arange(6))
series_obj.name = "added_variable"
variable_added = DataFrame.join(DF_obj, series_obj)

# Sort by column
DF_sorted = DF_obj.sort_values(by=[5], ascending=[False])
```

## Important Notes
- `axis=0` refers to rows (vertical operations)
- `axis=1` refers to columns (horizontal operations)
- `ignore_index=True` creates new sequential indices (0, 1, 2, ...)
- `ignore_index=False` preserves original indices (may have duplicates)
- When joining Series, ensure index alignment matches DataFrame rows
- `sort_values()` returns a new DataFrame (doesn't modify original)

## Use Cases
- Combining multiple datasets
- Merging data from different sources
- Reorganizing data structure
- Preparing data for analysis
- Data cleaning and transformation

## Best Practices
- Check index alignment before concatenating
- Use `ignore_index=True` when you want clean sequential indices
- Verify column names match when concatenating vertically
- Consider data types when joining Series to DataFrames

