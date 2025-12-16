# 04_06e: Visualizing Time Series

## Overview
This notebook demonstrates how to create time series visualizations using pandas, focusing on plotting data indexed by dates.

## Key Concepts

### 1. Reading Time Series Data
- **`pd.read_csv()`** with special parameters:
  - `index_col='Order Date'`: Sets date column as index
  - `parse_dates=True`: Converts date strings to datetime objects
  - `encoding='cp1252'`: Handles special characters in CSV

### 2. Time Series Plotting
- **`df['column'].plot()`**: Creates line plot with dates on x-axis
- Pandas automatically handles date formatting on x-axis
- Index must be datetime type for proper time series visualization

### 3. Sampling Data
- **`df.sample(n=100, random_state=25, axis=0)`**: Randomly samples rows
  - `n=100`: Number of samples
  - `random_state=25`: Seed for reproducibility
  - `axis=0`: Sample rows (not columns)
- Useful for large datasets where plotting all points is impractical

### 4. Adding Labels
- Standard matplotlib labels work with time series
- `plt.xlabel('Order Date')`: Labels x-axis
- `plt.ylabel('Order Quantity')`: Labels y-axis
- `plt.title('Superstore Sales')`: Adds title

## Code Breakdown

```python
# Read CSV with date index
address = '/workspaces/python-for-data-science-and-machine-learning-essential-training-part-1-3006708/data/Superstore-Sales.csv'
df = pd.read_csv(address, 
                 index_col='Order Date', 
                 encoding='cp1252', 
                 parse_dates=True)

# Simple time series plot
df['Order Quantity'].plot()

# Sample data for better visualization
df2 = df.sample(n=100, random_state=25, axis=0)

# Time series with labels
plt.xlabel('Order Date')
plt.ylabel('Order Quantity')
plt.title('Superstore Sales')
df2['Order Quantity'].plot()
```

## Important Notes
- `parse_dates=True` is crucial for time series visualization
- Setting date column as index enables automatic date formatting
- Sampling helps when dataset is too large to plot effectively
- `random_state` ensures reproducible sampling
- Pandas automatically formats dates on x-axis

## Use Cases
- Analyzing trends over time
- Identifying patterns and seasonality
- Monitoring changes in metrics
- Business analytics and reporting
- Financial data visualization

## Time Series Best Practices
- Use appropriate date range for analysis
- Sample large datasets for initial exploration
- Consider resampling (daily, weekly, monthly) for different views
- Handle missing dates appropriately
- Use appropriate time intervals for x-axis

## Common Time Series Operations
```python
# Resample to different frequency
df.resample('M').mean()  # Monthly average
df.resample('W').sum()   # Weekly sum

# Filter by date range
df['2020-01-01':'2020-12-31']

# Rolling window
df.rolling(window=7).mean()  # 7-day moving average
```

## Data Considerations
- Ensure date column is in proper format
- Handle timezone if relevant
- Consider missing dates (holidays, weekends)
- Large datasets may need sampling or aggregation

