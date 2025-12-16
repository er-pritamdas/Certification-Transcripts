# 05_02e: Generating Summary Statistics using Pandas and SciPy

## Overview
This notebook demonstrates how to calculate various summary statistics using pandas and scipy, including measures of central tendency, dispersion, and distribution.

## Key Concepts

### 1. Loading Data
- Reads mtcars dataset
- Renames columns for clarity
- Prepares data for statistical analysis

### 2. Measures of Central Tendency
- **`sum()`**: Sum of all values
  - `axis=1`: Sum across rows
  - `numeric_only=True`: Only numeric columns
- **`median()`**: Middle value when sorted
- **`mean()`**: Average value
- **`max()`**: Maximum value
- **`idxmax()`**: Index of maximum value

### 3. Measures of Dispersion
- **`std()`**: Standard deviation (spread of data)
- **`var()`**: Variance (square of standard deviation)

### 4. Distribution Analysis
- **`value_counts()`**: Counts frequency of each unique value
  - Useful for categorical data
- **`describe()`**: Comprehensive summary statistics
  - Includes: count, mean, std, min, 25%, 50%, 75%, max

## Code Breakdown

```python
# Load data
address = '/workspaces/python-for-data-science-and-machine-learning-essential-training-part-1-3006708/data/mtcars.csv'
cars = pd.read_csv(address)
cars.columns = ['car_names','mpg','cyl','disp', 'hp', 'drat', 'wt', 'qsec', 'vs', 'am', 'gear', 'carb']

# Sum operations
cars.sum()                           # Sum all columns
cars.sum(axis=1, numeric_only=True)  # Sum across rows

# Central tendency
cars.median(numeric_only='True')
cars.mean(numeric_only='True')
cars.max()
mpg.idxmax()  # Index of maximum mpg

# Dispersion
cars.std(numeric_only='True')
cars.var(numeric_only='True')

# Distribution
gear = cars.gear
gear.value_counts()  # Frequency of each gear value

# Comprehensive summary
cars.describe()  # All summary statistics
```

## Important Notes
- `numeric_only=True` prevents errors with non-numeric columns
- `axis=0` (default) operates on columns
- `axis=1` operates on rows
- `describe()` provides quick overview of numeric data
- `value_counts()` is useful for categorical variables

## Use Cases
- Initial data exploration
- Understanding data distribution
- Identifying outliers
- Data quality assessment
- Statistical analysis preparation

## Summary Statistics Explained
- **Count**: Number of non-null values
- **Mean**: Average
- **Std**: Standard deviation (measure of spread)
- **Min/Max**: Range of values
- **25%/50%/75%**: Quartiles (percentiles)
  - 50% = Median

## Additional Statistics
```python
# Percentiles
cars.quantile([0.25, 0.5, 0.75])

# Skewness (asymmetry)
cars.skew()

# Kurtosis (tail heaviness)
cars.kurtosis()
```

## Best Practices
- Always use `numeric_only=True` when working with mixed data types
- Use `describe()` for quick data overview
- Check `value_counts()` for categorical variables
- Understand what each statistic tells you about your data

