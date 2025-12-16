# 05_01e: Using NumPy to Perform Arithmetic Operations on Data

## Overview
This notebook demonstrates basic NumPy array creation and arithmetic operations, including element-wise operations and array creation methods.

## Key Concepts

### 1. Configuration
- **`np.set_printoptions(precision=2)`**: Sets display precision to 2 decimal places
- Affects how arrays are printed, not actual calculations

### 2. Creating Arrays
- **From lists**: `np.array([1,2,3,4,5,6])` - 1D array
- **From nested lists**: `np.array([[10,20,30],[40,50,60]])` - 2D array
- **Random arrays**: `36*np.random.randn(6)` - Random values
  - `np.random.seed(25)` - Sets seed for reproducibility
  - `randn()` generates values from standard normal distribution
- **Sequential arrays**: `np.arange(1,35)` - Creates sequence from 1 to 34

### 3. Arithmetic Operations
All operations are **element-wise**:
- **Multiplication**: `a*10` - Multiplies each element by 10
- **Addition**: `c+a` - Adds corresponding elements
- **Subtraction**: `c-a` - Subtracts corresponding elements
- **Multiplication**: `c*a` - Multiplies corresponding elements
- **Division**: `c/a` - Divides corresponding elements

## Code Breakdown

```python
# Set display precision
np.set_printoptions(precision=2)

# Create 1D array from list
a = np.array([1,2,3,4,5,6])

# Create 2D array from nested list
b = np.array([[10,20,30],[40,50,60]])

# Create random array
np.random.seed(25)
c = 36*np.random.randn(6)

# Create sequential array
d = np.arange(1,35)

# Arithmetic operations (element-wise)
a*10      # Multiply by scalar
c+a       # Add arrays
c-a       # Subtract arrays
c*a       # Multiply arrays
c/a       # Divide arrays
```

## Important Notes
- NumPy operations are element-wise by default
- Arrays must have compatible shapes for operations
- Broadcasting allows operations between arrays of different shapes
- `np.random.seed()` ensures reproducible random numbers
- `np.arange()` is similar to Python's `range()` but returns array

## Use Cases
- Mathematical computations on datasets
- Data transformation
- Statistical calculations
- Scientific computing
- Machine learning preprocessing

## Array Creation Methods
- **`np.array()`**: From Python lists
- **`np.arange()`**: Sequential numbers
- **`np.linspace()`**: Evenly spaced numbers
- **`np.zeros()`**: Array of zeros
- **`np.ones()`**: Array of ones
- **`np.random.randn()`**: Random normal distribution
- **`np.random.rand()`**: Random uniform distribution

## Broadcasting Rules
- Arrays with different shapes can be combined if:
  1. Dimensions are equal, or
  2. One dimension is 1
- Example: `(3,1) + (1,3)` broadcasts to `(3,3)`

## Best Practices
- Use `np.random.seed()` for reproducibility
- Understand array shapes before operations
- Use appropriate precision for display
- Leverage broadcasting for efficient operations

