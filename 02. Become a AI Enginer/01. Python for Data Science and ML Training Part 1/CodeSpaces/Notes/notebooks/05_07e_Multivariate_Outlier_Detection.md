# 05_07e: Multivariate Analysis for Outlier Detection

## Overview
This notebook demonstrates multivariate outlier detection methods, analyzing relationships between multiple variables simultaneously to identify unusual observations.

## Key Concepts

### 1. Configuration
- Sets up matplotlib and seaborn
- Configures figure size and style

### 2. Loading Data
- Reads Iris dataset
- Separates features and target variable
- Prepares for multivariate analysis

### 3. Grouped Boxplots
- **`sns.boxplot(x='Species', y='Sepal Length', data=df, hue='Species')`**
- Compares distributions across groups
- Shows outliers within each group
- Helps identify outliers relative to group norms

### 4. Scatter Plot Matrix
- **`sns.pairplot(df, hue='Species', palette='hls')`**
- Shows pairwise relationships between all variables
- Color-coded by category (Species)
- Identifies outliers in multivariate space
- Points that don't follow patterns are potential outliers

## Code Breakdown

```python
# Load Iris dataset
address = '/workspaces/python-for-data-science-and-machine-learning-essential-training-part-1-3006708/data/iris.data.csv'
df = pd.read_csv(filepath_or_buffer=address, header=None, sep=',')
df.columns = ['Sepal Length', 'Sepal Width', 'Petal Length', 'Petal Width', 'Species']
x = df.iloc[:,0:4].values
y = df.iloc[:,4].values

# Grouped boxplot
sns.boxplot(x='Species', y='Sepal Length', data=df, 
            hue='Species', palette='hls', legend=False)

# Scatter plot matrix
sns.pairplot(df, hue='Species', palette='hls')
```

## Important Notes
- **Multivariate outliers**: Unusual combinations of variables
- May not be outliers in univariate analysis
- Requires considering relationships between variables
- Visual inspection is key for multivariate outliers
- Grouped analysis helps identify outliers within categories

## Use Cases
- Advanced data quality assessment
- Machine learning preprocessing
- Anomaly detection
- Understanding data structure
- Identifying misclassified or unusual observations

## Multivariate vs Univariate
- **Univariate**: Considers one variable at a time
- **Multivariate**: Considers relationships between variables
- A point can be:
  - Normal in univariate, outlier in multivariate
  - Outlier in univariate, normal in multivariate
  - Outlier in both

## Scatter Plot Matrix Benefits
- Shows all pairwise relationships simultaneously
- Identifies outliers in 2D space
- Reveals patterns and clusters
- Color-coding by category shows group separation
- Helps understand data structure

## Advanced Multivariate Methods
- **Mahalanobis distance**: Measures distance in multivariate space
- **Isolation Forest**: Machine learning method
- **DBSCAN**: Clustering-based outlier detection
- **PCA**: Dimension reduction for visualization

## Best Practices
- Start with visual inspection (pairplot)
- Compare univariate and multivariate results
- Consider context (group membership)
- Use multiple methods for confirmation
- Document outlier identification process

