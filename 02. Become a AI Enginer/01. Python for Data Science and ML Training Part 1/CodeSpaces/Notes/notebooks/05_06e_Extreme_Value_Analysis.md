# 05_06e: Extreme Value Analysis using Univariate Methods

## Overview
This notebook demonstrates methods for identifying outliers in univariate (single variable) data using Tukey boxplots and descriptive statistics.

## Key Concepts

### 1. Loading Data
- Reads Iris dataset (classic machine learning dataset)
- Separates features (X) and target (y)
- Prepares data for outlier analysis

### 2. Tukey Boxplots
- **`df.boxplot()`**: Creates boxplot for all numeric columns
- Visual method for identifying outliers
- Shows: median, quartiles, whiskers, and outliers
- Outliers appear as points beyond whiskers

### 3. Identifying Outliers
- **Upper outliers**: Values > Q3 + 1.5×IQR
- **Lower outliers**: Values < Q1 - 1.5×IQR
- **Boolean indexing**: `(Sepal_width>4)` creates boolean mask
- **Filtering**: `df[iris_outliers]` returns outlier rows

### 4. Descriptive Statistics
- **`describe()`**: Provides summary statistics
  - Count, mean, std, min, 25%, 50%, 75%, max
- Helps understand data distribution
- Identifies potential outliers through extreme values

## Code Breakdown

```python
# Load Iris dataset
address = '/workspaces/python-for-data-science-and-machine-learning-essential-training-part-1-3006708/data/iris.data.csv'
df = pd.read_csv(filepath_or_buffer=address, header=None, sep=',')
df.columns = ['Sepal Length', 'Sepal Width', 'Petal Length', 'Petal Width', 'Species']
x = df.iloc[:,0:4].values
y = df.iloc[:,4].values

# Create boxplot
df.boxplot(return_type='dict')
plt.plot()

# Identify upper outliers
Sepal_width = x[:,1]
iris_outliers = (Sepal_width>4)
df[iris_outliers]

# Identify lower outliers
iris_outliers = (Sepal_width<2.05)
df[iris_outliers]

# Descriptive statistics
pd.options.display.float_format = '{:.1f}'.format
X_df = pd.DataFrame(x)
X_df.describe()
```

## Important Notes
- **IQR (Interquartile Range)**: Q3 - Q1
- **Whiskers**: Extend to 1.5×IQR from quartiles
- **Outliers**: Points beyond whiskers
- Boxplots show distribution shape and outliers simultaneously
- Descriptive statistics provide numerical summary

## Use Cases
- Data quality assessment
- Preprocessing for machine learning
- Identifying measurement errors
- Understanding data distribution
- Data cleaning

## Tukey Method
- **Q1 (25th percentile)**: Lower quartile
- **Q3 (75th percentile)**: Upper quartile
- **IQR**: Q3 - Q1
- **Lower fence**: Q1 - 1.5×IQR
- **Upper fence**: Q3 + 1.5×IQR
- Values outside fences are considered outliers

## Boxplot Components
- **Box**: Contains middle 50% of data (IQR)
- **Line in box**: Median (50th percentile)
- **Whiskers**: Extend to 1.5×IQR
- **Outliers**: Points beyond whiskers (marked individually)

## Handling Outliers
1. **Investigate**: Are they errors or real values?
2. **Remove**: If measurement errors
3. **Transform**: Log, square root, etc.
4. **Cap**: Replace with min/max thresholds
5. **Keep**: If legitimate extreme values

## Best Practices
- Always visualize data first (boxplots)
- Check descriptive statistics
- Investigate outliers before removing
- Consider domain knowledge
- Document outlier handling decisions

