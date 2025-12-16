# 06_02e: Transforming Dataset Distributions

## Overview
This notebook demonstrates data transformation techniques including normalization (Min-Max scaling) and standardization (Z-score normalization) for machine learning preprocessing.

## Key Concepts

### 1. Loading Data
- Reads mtcars dataset
- Prepares for transformation demonstration

### 2. Normalization (Min-Max Scaling)
- **`MinMaxScaler()`**: Scales data to range [0, 1]
- Formula: `(x - min) / (max - min)`
- Preserves relationships, changes scale
- **`.fit()`**: Learns min and max from data
- **`.transform()`**: Applies scaling

### 3. Standardization (Z-score Normalization)
- **`scale()`**: Standardizes data to mean=0, std=1
- Formula: `(x - mean) / std`
- Centers data around zero
- Useful for algorithms sensitive to scale

### 4. Visualization
- Plots original and transformed data
- Shows how transformations affect data distribution

## Code Breakdown

```python
from sklearn.preprocessing import MinMaxScaler, scale

# Load data
address = '/workspaces/python-for-data-science-and-machine-learning-essential-training-part-1-3006708/data/mtcars.csv'
dataset = pd.read_csv(address)

# Plot original data
plt.plot(dataset[['mpg']])

# Normalization (Min-Max Scaling)
minmax_scalar = MinMaxScaler()
minmax_scalar.fit(dataset[['mpg']])
scaled_data = minmax_scalar.transform(dataset[['mpg']])
plt.plot(scaled_data)

# Standardization (Z-score)
standard_scalar = scale(dataset[['mpg']])
plt.plot(standard_scalar)
```

## Important Notes
- **Normalization**: Bounds data to [0, 1] range
- **Standardization**: Centers at 0, scales to unit variance
- **Fit on training data**: Learn parameters from training set only
- **Transform both**: Apply same transformation to train and test
- **Different purposes**: Choose based on algorithm requirements

## Use Cases
- Preparing data for machine learning
- Algorithms sensitive to feature scale (SVM, neural networks, k-means)
- Combining features with different units
- Improving algorithm convergence
- Distance-based algorithms

## Normalization vs Standardization

### Normalization (Min-Max)
- **Range**: [0, 1]
- **Preserves**: Relative relationships
- **Sensitive to**: Outliers (min/max affected)
- **Use when**: 
  - Bounded range needed
  - No outliers
  - Neural networks (often prefer [0,1])

### Standardization (Z-score)
- **Mean**: 0
- **Std**: 1
- **Range**: Unbounded (can be negative)
- **Robust to**: Outliers (uses mean/std)
- **Use when**: 
  - Normal distribution assumed
  - Outliers present
  - PCA, clustering, SVM

## Transformation Pipeline
1. **Split data**: Train/test split first
2. **Fit scaler**: On training data only
3. **Transform**: Both train and test with same scaler
4. **Never fit on test**: Prevents data leakage

## Common Mistakes
- Fitting on entire dataset (including test)
- Different scalers for train and test
- Forgetting to transform test data
- Not handling missing values first

## Best Practices
- Always split before scaling
- Fit on training, transform both
- Choose method based on algorithm
- Document transformation decisions
- Check for outliers before scaling

