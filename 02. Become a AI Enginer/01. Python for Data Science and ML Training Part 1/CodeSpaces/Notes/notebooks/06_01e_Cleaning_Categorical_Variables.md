# 06_01e: Cleaning and Treating Categorical Variables

## Overview
This notebook demonstrates techniques for preprocessing categorical variables for machine learning, including handling missing values and encoding categorical data.

## Key Concepts

### 1. Creating Data with Missing Values
- Creates DataFrame with categorical column containing NaN values
- Demonstrates real-world data quality issues

### 2. Dropping Columns
- **`df.drop('column', axis=1)`**: Removes entire column
- Used when column has too many missing values or is not useful
- `axis=1` specifies column (not row)

### 3. Label Encoding
- **`LabelEncoder()`**: Converts categorical labels to numeric codes
- **`.fit()`**: Learns mapping from categories to numbers
- **`.transform()`**: Applies encoding to data
- Creates integer codes: 0, 1, 2, 3, ...
- **Limitation**: Implies ordinal relationship (may not be appropriate)

### 4. One-Hot Encoding
- **`OneHotEncoder(sparse_output=False)`**: Creates binary columns for each category
- Each category becomes a separate binary (0/1) column
- **`.fit()`**: Learns categories
- **`.transform()`**: Creates binary matrix
- **`.categories_`**: Access learned categories
- **Advantage**: No ordinal assumption

## Code Breakdown

```python
from sklearn.preprocessing import LabelEncoder, OneHotEncoder

# Create data with missing values
data = {'names':['steve', 'john', 'richard', 'sarah', 'randy', 'micheal', 'julie'],
        'age':[20, 22, 20, 21, 24, 23, 22],
        'gender':['Male', 'Male', np.nan, 'Female', np.nan, 'Male', np.nan],
        'rank':[2, 1, 4, 5, 3, 7, 6]}
df = DataFrame(data)

# Drop column with too many missing values
df = df.drop('gender', axis=1)

# Label Encoding
label_encoder = LabelEncoder()
label_encoder.fit(df['names'])
label_encoded_names = label_encoder.transform(df['names'])
# Result: [0, 1, 2, 3, 4, 5, 6] (numeric codes)

# One-Hot Encoding
onehot_encoder = OneHotEncoder(sparse_output=False)
onehot_encoder.fit(df[['names']])
onehot_encoded_names = onehot_encoder.transform(df[['names']])
# Result: Binary matrix with one column per category

# Create DataFrame from one-hot encoding
onehot_encoded_df = DataFrame(onehot_encoded_names, 
                              columns=onehot_encoder.categories_)
onehot_encoded_df['names'] = df[['names']]
```

## Important Notes
- **Label Encoding**: Implies order (0 < 1 < 2), may mislead algorithms
- **One-Hot Encoding**: No order assumption, but creates many columns
- **Sparse output**: `sparse_output=False` returns dense array (easier to work with)
- **Column names**: One-hot encoding creates columns named after categories
- **Missing values**: Should be handled before encoding

## Use Cases
- Preparing data for machine learning
- Converting categorical to numeric format
- Feature engineering
- Data preprocessing pipeline

## Label Encoding vs One-Hot Encoding

### Label Encoding
- **Pros**: 
  - Simple, one column
  - Memory efficient
- **Cons**: 
  - Implies ordinal relationship
  - May mislead algorithms
- **Use when**: 
  - Ordinal categories (e.g., low, medium, high)
  - Tree-based algorithms (less sensitive to encoding)

### One-Hot Encoding
- **Pros**: 
  - No ordinal assumption
  - Each category independent
- **Cons**: 
  - Creates many columns (curse of dimensionality)
  - Memory intensive
- **Use when**: 
  - Nominal categories (e.g., colors, cities)
  - Linear models
  - Neural networks

## Handling Missing Categorical Values
1. **Drop column**: If too many missing
2. **Drop rows**: If few missing
3. **Fill with mode**: Most common category
4. **Fill with "Unknown"**: New category
5. **Predict**: Use other features to predict

## Best Practices
- Handle missing values before encoding
- Choose encoding based on algorithm and data type
- Consider dimensionality impact
- Use one-hot for nominal, label for ordinal
- Document encoding decisions

