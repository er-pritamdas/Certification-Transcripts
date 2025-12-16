# 08_06e: Seaborn Visualizations in Streamlit

## Overview
This notebook demonstrates integrating Seaborn visualizations with Streamlit, using the Iris dataset to create histograms, boxplots, and scatter plots with Seaborn's statistical visualization capabilities.

## Key Concepts

### 1. Loading Dataset
- **`load_iris()`**: Loads famous Iris dataset from sklearn
- **Dataset structure**: 
  - `iris_data.data`: Feature matrix (150 samples × 4 features)
  - `iris_data.feature_names`: Column names
- **Creating DataFrame**: Converts to pandas DataFrame for easier manipulation

### 2. Seaborn Integration
- **`import seaborn as sns`**: Seaborn library
- **Works with matplotlib**: Creates figures that can be displayed in Streamlit
- **Statistical plots**: Built-in statistical analysis

### 3. Histogram (Distribution Plot)
- **`sns.histplot(data=data, bins=20)`**: Creates histogram
  - `data`: DataFrame to plot
  - `bins=20`: Number of bins for histogram
- Shows distribution of all numeric columns
- Overlaid histograms for each feature

### 4. Boxplot
- **`sns.boxplot(data=data)`**: Creates boxplot
- Shows distribution summary: median, quartiles, outliers
- One box per numeric column
- Useful for comparing distributions

### 5. Scatter Plot
- **`sns.scatterplot(data=data)`**: Creates scatter plot matrix
- Shows pairwise relationships between features
- Can identify correlations and patterns
- Color-coded if hue specified

### 6. Multiple Plots
- Creates separate figures for each plot type
- Each displayed with `st.pyplot(fig)`
- Can be organized in Streamlit layout

## Code Breakdown

```python
import streamlit as st
import seaborn as sns
import matplotlib.pyplot as plt
import pandas as pd
from sklearn.datasets import load_iris

# Load Iris dataset
iris_data = load_iris()

# Create DataFrame
data = pd.DataFrame(iris_data.data, columns=iris_data.feature_names)
# Columns: ['sepal length (cm)', 'sepal width (cm)', 
#          'petal length (cm)', 'petal width (cm)']

# Histogram
fig = plt.figure()
sns.histplot(data=data, bins=20)
st.pyplot(fig)

# Boxplot
fig = plt.figure()
sns.boxplot(data=data)
st.pyplot(fig)

# Scatter plot
fig = plt.figure()
sns.scatterplot(data=data)
st.pyplot(fig)
```

## Important Notes
- **Seaborn + Matplotlib**: Seaborn uses matplotlib, so create figure first
- **DataFrame input**: Seaborn works well with DataFrames
- **Automatic styling**: Seaborn provides better defaults than matplotlib
- **Statistical plots**: Built-in statistical analysis
- **Multiple plots**: Each needs separate figure object

## Use Cases
- Exploratory data analysis
- Statistical visualization
- Data distribution analysis
- Pattern identification
- Data science dashboards

## Seaborn Advantages
- **Better defaults**: Attractive styling out of the box
- **Statistical plots**: Built-in statistical analysis
- **Easy DataFrame integration**: Works seamlessly with pandas
- **Color palettes**: Professional color schemes
- **Less code**: More concise than matplotlib

## Plot Types Demonstrated

### Histogram (histplot)
- Shows data distribution
- Multiple features overlaid
- Identifies skewness, modes
- Useful for understanding data shape

### Boxplot
- Summary statistics visualization
- Shows median, quartiles, outliers
- Compares distributions across features
- Identifies outliers easily

### Scatter Plot
- Pairwise relationships
- Correlation visualization
- Pattern identification
- Can show clusters or trends

## Enhanced Seaborn Options
```python
# Histogram with KDE
sns.histplot(data=data, kde=True)  # Add density curve

# Boxplot by category
sns.boxplot(x='species', y='sepal_length', data=df)

# Scatter with hue
sns.scatterplot(x='sepal_length', y='petal_length', 
                hue='species', data=df)
```

## Best Practices
- Use Seaborn for statistical plots
- Combine with Streamlit for interactivity
- Organize multiple plots clearly
- Use appropriate plot types for data
- Leverage Seaborn's styling
- Document data sources

## Streamlit Layout Integration
```python
# Side by side
col1, col2 = st.columns(2)
with col1:
    st.pyplot(fig1)
with col2:
    st.pyplot(fig2)

# In tabs
tab1, tab2, tab3 = st.tabs(["Histogram", "Boxplot", "Scatter"])
with tab1:
    st.pyplot(fig1)
```

