# 04_02e: Creating Standard Data Graphics

## Overview
This notebook demonstrates creating various standard data visualizations using matplotlib and pandas, including line charts, bar charts, pie charts, and saving plots to files.

## Key Concepts

### 1. Imports
- `numpy.random.randn`: For generating random data
- `matplotlib.pyplot`: Main plotting library
- `pandas`: For data manipulation and plotting

### 2. Line Charts
- **From lists**: `plt.plot(x, y)` where x and y are Python lists
- **From Pandas objects**: `series.plot()` or `dataframe.plot()`
  - Pandas integrates plotting directly into Series and DataFrame objects
  - Automatically uses index as x-axis

### 3. Bar Charts
- **From lists**: `plt.bar(x, y)`
- **From Pandas**: `series.plot(kind='bar')` or `series.plot(kind='barh')`
  - `kind='bar'`: Vertical bars
  - `kind='barh'`: Horizontal bars

### 4. Pie Charts
- `plt.pie(values)`: Creates pie chart from list of values
- Automatically calculates proportions

### 5. Saving Plots
- `plt.savefig('filename.png')`: Saves current plot to file
- Common formats: PNG, PDF, SVG, JPG
- Should be called before `plt.show()`

## Code Breakdown

```python
# Line chart from list
x = range(1,10)
y = [1,2,3,4,0,4,3,2,1]
plt.plot(x,y)

# Line chart from Pandas Series
mpg = cars['mpg']
mpg.plot()

# Line chart from Pandas DataFrame (multiple series)
df = cars[['cyl', 'wt', 'mpg']]
df.plot()

# Bar chart from list
plt.bar(x,y)

# Bar chart from Pandas
mpg.plot(kind='bar')   # Vertical
mpg.plot(kind='barh')  # Horizontal

# Pie chart
x = [1,2,3,4,0.5]
plt.pie(x)
plt.show()

# Saving plot
plt.pie(x)
plt.savefig('pie_chart.png')
plt.show()
```

## Important Notes
- Pandas `.plot()` method is convenient for quick visualizations
- Multiple columns in DataFrame create multiple lines automatically
- `kind` parameter specifies plot type for pandas plots
- Always save before showing if you want to preserve the plot
- File format is determined by extension in filename

## Use Cases
- Quick exploratory data analysis
- Visualizing time series data
- Comparing categories
- Creating publication-ready figures
- Data presentation and reporting

## Pandas Plot Types
- `kind='line'`: Line plot (default)
- `kind='bar'`: Vertical bar chart
- `kind='barh'`: Horizontal bar chart
- `kind='hist'`: Histogram
- `kind='box'`: Box plot
- `kind='scatter'`: Scatter plot
- `kind='pie'`: Pie chart

## Best Practices
- Use pandas `.plot()` for quick visualizations
- Use matplotlib directly for more control
- Save plots in high-resolution formats (PNG, PDF) for presentations
- Use appropriate plot types for your data type

