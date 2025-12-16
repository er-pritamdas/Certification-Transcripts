# 02_03e: Data Filtering and Selection

## Overview
This notebook demonstrates how to filter and select data in pandas DataFrames using various indexing methods, comparison operators, and masking techniques.

## Key Concepts

### 1. Creating a DataFrame
- Creates a DataFrame using `np.arange(0,90,3).reshape(10,3)` to generate numbers from 0 to 87 in steps of 3
- Reshapes into a 10x3 matrix
- Sets custom row and column labels

### 2. Indexing with `.iloc[]`
- **Single value access**: `numbers_df.iloc[0,1]` - Accesses element at row 0, column 1
- **Modifying values**: `numbers_df.iloc[0,1] = 20` - Updates a specific cell value
- **Multiple rows/columns**: `numbers_df.iloc[[1,2,4],[1,2]]` - Selects specific rows (1,2,4) and columns (1,2)
- **Slicing**: `numbers_df.iloc[2:6,1:3]` - Selects rows 2-5 and columns 1-2 (exclusive end)

### 3. Comparison Operators and Masking
- **Creating masks**: `mask = numbers_df > 30` - Creates a boolean DataFrame where True indicates values > 30
- **Filtering with masks**: `numbers_df[mask]` - Returns only rows/columns where condition is True
- **Conditional assignment**: `numbers_df[numbers_df>30] = 0` - Replaces all values > 30 with 0

## Code Breakdown

```python
# Create DataFrame with custom index and columns
numbers_df = DataFrame(np.arange(0,90,3).reshape(10,3), 
                      index = ['row 1','row 2',...,'row 10'],
                      columns = ['column 1','column 2','column 3'])
```

## Important Notes
- `.iloc[]` uses integer-based indexing (0-indexed)
- Masking creates boolean DataFrames that can be used for filtering
- Comparison operators work element-wise on DataFrames
- Slicing with `.iloc[]` uses exclusive end (like Python lists)

## Use Cases
- Data cleaning (replacing outliers)
- Conditional data selection
- Subsetting data based on criteria
- Data transformation based on conditions

