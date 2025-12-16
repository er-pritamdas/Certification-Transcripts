# 06_03e: Applied Machine Learning - Starter Problem

## Overview
This notebook demonstrates a complete machine learning workflow using the Iris dataset, including data preparation, train-test split, model training, prediction, and evaluation.

## Key Concepts

### 1. Imports
- **`train_test_split`**: Splits data into training and testing sets
- **`DecisionTreeClassifier`**: Decision tree classification algorithm
- **`metrics`**: Evaluation metrics for model performance

### 2. Loading Data
- Reads Iris dataset (classic classification problem)
- Contains 4 features and 3 species classes
- **`.head()`**: Preview first few rows
- **`.unique()`**: Check unique class labels

### 3. Feature and Label Separation
- **Features (X)**: Input variables (columns 1-4)
  - `dataset.iloc[:,1:5]` - All rows, columns 1-4
- **Labels (y)**: Target variable (column 5)
  - `dataset.iloc[:,5]` - All rows, column 5

### 4. Train-Test Split
- **`train_test_split(X, y, test_size=0.3, random_state=0)`**
- **`test_size=0.3`**: 30% for testing, 70% for training
- **`random_state=0`**: Ensures reproducible split
- Returns: X_train, X_test, y_train, y_test

### 5. Model Training
- **`DecisionTreeClassifier()`**: Creates classifier instance
- **`.fit(X_train, y_train)`**: Trains model on training data
- Model learns patterns from training examples

### 6. Prediction
- **`.predict(X_test)`**: Makes predictions on test data
- Returns predicted class labels for test samples

### 7. Evaluation
- **`accuracy_score(y_test, y_predict)`**: Calculates accuracy
- Accuracy = (Correct predictions) / (Total predictions)
- Result: 0.9778 (97.78% accuracy)

## Code Breakdown

```python
from sklearn.model_selection import train_test_split
from sklearn.tree import DecisionTreeClassifier
from sklearn import metrics

# Load data
address = '/workspaces/python-for-data-science-and-machine-learning-essential-training-part-1-3006708/data/iris.csv'
dataset = pd.read_csv(address)

# Check unique classes
dataset.Species.unique()

# Separate features and labels
X = dataset.iloc[:,1:5]  # Features (columns 1-4)
y = dataset.iloc[:,5]    # Labels (column 5)

# Train-test split
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.3, random_state=0)

# Train model
clf = DecisionTreeClassifier()
clf.fit(X_train, y_train)

# Make predictions
y_predict = clf.predict(X_test)

# Evaluate
accuracy = metrics.accuracy_score(y_test, y_predict)
print("Accuracy:", accuracy)  # Output: 0.9778
```

## Important Notes
- **Train-test split**: Essential to evaluate on unseen data
- **Random state**: Ensures reproducible results
- **70-30 split**: Common default, adjust based on dataset size
- **Decision trees**: Simple, interpretable, no scaling needed
- **Accuracy**: Simple metric, may not tell full story

## Use Cases
- Classification problems
- Supervised learning
- Pattern recognition
- Predictive modeling

## Machine Learning Workflow
1. **Load data**: Get your dataset
2. **Explore data**: Understand structure and quality
3. **Prepare data**: Clean, transform, encode
4. **Split data**: Train/test (and validation if needed)
5. **Train model**: Fit on training data
6. **Evaluate**: Test on unseen data
7. **Iterate**: Improve model if needed

## Decision Tree Classifier
- **Pros**: 
  - Easy to understand
  - No feature scaling needed
  - Handles non-linear relationships
  - Feature importance available
- **Cons**: 
  - Can overfit
  - Sensitive to small changes
  - May not generalize well

## Evaluation Metrics
- **Accuracy**: Overall correctness
- **Precision**: Of positive predictions, how many correct
- **Recall**: Of actual positives, how many found
- **F1-score**: Harmonic mean of precision and recall
- **Confusion matrix**: Detailed breakdown

## Best Practices
- Always split data before any preprocessing
- Use random_state for reproducibility
- Evaluate on test set only once
- Consider multiple metrics
- Start simple (decision tree), then try complex models
- Document your workflow

