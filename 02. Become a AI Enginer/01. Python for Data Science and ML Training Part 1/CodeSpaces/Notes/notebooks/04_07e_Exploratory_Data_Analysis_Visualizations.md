# 04_07e: Exploratory Data Analysis Visualizations

## Overview
This notebook demonstrates various exploratory data analysis (EDA) visualization techniques including histograms, scatter plots, scatter plot matrices, and boxplots.

## Key Concepts

### 1. Configuration
- **`rcParams['figure.figsize']`**: Sets figure size to 5x6 inches
- **`sns.set_style('whitegrid')`**: Applies seaborn styling
- **`scatter_matrix`**: Imported from `pandas.plotting` for scatter plot matrices

### 2. Histograms
- **Pandas**: `mpg.plot(kind='hist')` - Simple histogram
- **Matplotlib**: `plt.hist(mpg)` - More control over bins
- **Seaborn**: `sns.displot(mpg)` - Enhanced distribution plot with options
- Shows distribution of numeric data

### 3. Scatter Plots
- **Pandas**: `cars.plot(kind='scatter', x='hp', y='mpg', c=['darkgray'], s=150)`
  - `c`: Color
  - `s`: Size of points
- **Seaborn**: `sns.regplot(x='hp', y='mpg', data=cars, scatter=True)`
  - Includes regression line
  - Better default styling

### 4. Scatter Plot Matrix
- **Seaborn**: `sns.pairplot(cars)` - Creates matrix of scatter plots
  - Shows relationships between all numeric variables
  - Diagonal shows distributions
- **Subset**: `sns.pairplot(cars_subset)` - Focus on specific columns

### 5. Boxplots
- **Pandas**: `cars.boxplot(column='mpg', by='am')` - Grouped boxplots
  - Shows distribution, median, quartiles, outliers
- **Seaborn**: `sns.boxplot(x='am', y='mpg', data=cars, hue='am', palette='hls')`
  - More customization options
  - Better color schemes

## Code Breakdown

```python
# Histogram - Pandas
mpg.plot(kind='hist')

# Histogram - Matplotlib
plt.hist(mpg)
plt.plot()

# Histogram - Seaborn
sns.displot(mpg)

# Scatter plot - Pandas
cars.plot(kind='scatter', x='hp', y='mpg', c=['darkgray'], s=150)

# Scatter plot - Seaborn (with regression line)
sns.regplot(x='hp', y='mpg', data=cars, scatter=True)

# Scatter plot matrix
sns.pairplot(cars)
cars_subset = cars[['mpg', 'disp', 'hp', 'wt']]
sns.pairplot(cars_subset)

# Boxplot - Pandas
cars.boxplot(column='mpg', by='am')
cars.boxplot(column='wt', by='am')

# Boxplot - Seaborn
sns.boxplot(x='am', y='mpg', data=cars, hue='am', palette='hls')
```

## Important Notes
- Histograms show data distribution (shape, center, spread)
- Scatter plots reveal relationships between two variables
- Scatter plot matrices show all pairwise relationships
- Boxplots show distribution summary: median, quartiles, outliers
- Seaborn generally provides better default styling

## Use Cases
- Understanding data distributions
- Identifying relationships between variables
- Detecting outliers
- Comparing groups
- Initial data exploration

## Visualization Selection Guide
- **Histogram**: Single numeric variable distribution
- **Scatter plot**: Relationship between two numeric variables
- **Scatter plot matrix**: Multiple variable relationships
- **Boxplot**: Distribution comparison across groups

## Boxplot Components
- **Box**: Interquartile range (IQR)
- **Line in box**: Median
- **Whiskers**: 1.5 * IQR from quartiles
- **Points outside whiskers**: Outliers

## Best Practices
- Start with scatter plot matrices for overview
- Use histograms to understand distributions
- Use boxplots to compare groups
- Use scatter plots to investigate specific relationships
- Combine multiple visualizations for comprehensive EDA

