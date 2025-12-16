# 05_04e: Starting with Parametric Methods in Pandas and SciPy

## Overview
This notebook demonstrates parametric statistical methods, specifically the Pearson correlation coefficient, for measuring linear relationships between variables.

## Key Concepts

### 1. Configuration
- Sets up matplotlib and seaborn for visualization
- Configures figure size and style

### 2. Pairwise Relationships
- **`sns.pairplot()`**: Creates scatter plot matrix
- Visualizes relationships between all numeric variables
- Helps identify potential correlations

### 3. Pearson Correlation Coefficient
- Measures linear relationship between two variables
- Range: -1 to +1
  - **+1**: Perfect positive correlation
  - **0**: No linear correlation
  - **-1**: Perfect negative correlation
- **SciPy**: `pearsonr(x, y)` returns coefficient and p-value
- **Pandas**: `.corr()` calculates correlation matrix

### 4. Correlation Matrix
- **`x.corr()`**: Creates correlation matrix for DataFrame
- Shows pairwise correlations between all columns
- Symmetric matrix (correlation of A with B = B with A)

### 5. Visualization
- **`sns.heatmap()`**: Visualizes correlation matrix
- Color intensity represents correlation strength
- Easier to identify strong relationships

## Code Breakdown

```python
# Select variables for analysis
x = cars[['mpg','hp','qsec','wt']]
sns.pairplot(x)

# Calculate Pearson correlation - SciPy
from scipy.stats import pearsonr
mpg = cars['mpg']
hp = cars['hp']
qsec = cars['qsec']
wt = cars['wt']

pearsonr_coefficient, p_value = pearsonr(mpg, hp)
print('PearsonR Correlation Coefficient %0.3f' % (pearsonr_coefficient))
# Output: -0.776 (strong negative correlation)

# Calculate correlation matrix - Pandas
corr = x.corr()
corr

# Visualize correlation matrix
sns.heatmap(corr, 
            xticklabels=corr.columns.values, 
            yticklabels=corr.columns.values)
```

## Important Notes
- Pearson correlation measures LINEAR relationships only
- Correlation does not imply causation
- P-value indicates statistical significance
- Strong correlation: |r| > 0.7
- Moderate correlation: 0.3 < |r| < 0.7
- Weak correlation: |r| < 0.3

## Use Cases
- Feature selection for machine learning
- Understanding variable relationships
- Identifying multicollinearity
- Data exploration
- Hypothesis testing

## Correlation Interpretation
- **Positive**: As one increases, the other increases
- **Negative**: As one increases, the other decreases
- **Magnitude**: Strength of relationship
- **Sign**: Direction of relationship

## Example Results from Notebook
- mpg vs hp: -0.776 (strong negative - more horsepower, less mpg)
- mpg vs qsec: 0.419 (moderate positive)
- mpg vs wt: -0.868 (strong negative - heavier cars, less mpg)

## Additional Correlation Methods
```python
# Spearman (rank-based, non-parametric)
from scipy.stats import spearmanr
spearmanr(x, y)

# Kendall (rank-based)
from scipy.stats import kendalltau
kendalltau(x, y)
```

## Best Practices
- Visualize relationships first (pairplot)
- Check assumptions (linearity for Pearson)
- Consider non-parametric methods for non-linear relationships
- Use heatmaps for correlation matrices
- Interpret correlation in context of your data

