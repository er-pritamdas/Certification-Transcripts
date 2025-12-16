# 02_07e: Grouping and Aggregation

## Overview
This notebook demonstrates how to group data by column values and perform aggregate operations using pandas `groupby()` functionality.

## Key Concepts

### 1. Loading Data
- Reads CSV file from specified path
- Renames columns for better readability
- Uses mtcars dataset (motor trend car road tests)

### 2. Grouping Data
- **`groupby(column)`**: Groups DataFrame by values in specified column
  - Returns a GroupBy object
  - Groups rows that have the same value in the specified column

### 3. Aggregation Functions
- **`.mean(numeric_only=True)`**: Calculates mean for each group
  - `numeric_only=True` ensures only numeric columns are included
  - Returns DataFrame with group labels as index and aggregated values

## Code Breakdown

```python
# Load and prepare data
address = '/workspaces/python-for-data-science-and-machine-learning-essential-training-part-1-3006708/data/mtcars.csv'
cars = pd.read_csv(address)
cars.columns = ['car_names','mpg','cyl','disp', 'hp', 'drat', 'wt', 'qsec', 'vs', 'am', 'gear', 'carb']

# Group by cylinder count
cars_groups = cars.groupby(cars['cyl'])

# Calculate mean for each group
cars_groups.mean(numeric_only=True)
```

## Important Notes
- `groupby()` creates a GroupBy object - it doesn't return data until an aggregation function is called
- `numeric_only=True` prevents errors when columns contain non-numeric data
- The grouped column becomes the index of the resulting DataFrame
- Multiple aggregation functions can be applied: `.agg(['mean', 'sum', 'count'])`

## Use Cases
- Analyzing data by categories
- Comparing groups (e.g., performance by cylinder count)
- Data summarization
- Statistical analysis by groups
- Creating summary statistics

## Common Aggregation Functions
- `.mean()`: Average
- `.sum()`: Sum
- `.count()`: Count of non-null values
- `.min()`: Minimum
- `.max()`: Maximum
- `.std()`: Standard deviation
- `.median()`: Median
- `.agg(['mean', 'sum'])`: Multiple aggregations

## Advanced Usage
```python
# Group by multiple columns
cars.groupby(['cyl', 'am']).mean()

# Custom aggregation
cars.groupby('cyl').agg({
    'mpg': 'mean',
    'hp': ['min', 'max', 'mean']
})
```

