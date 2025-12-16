# 05_05e: Delving into Non-parametric Methods using Pandas and SciPy

## Overview
This notebook demonstrates non-parametric statistical methods including Spearman rank correlation and Chi-square tests for independence, which don't assume normal distribution.

## Key Concepts

### 1. Configuration
- Sets up matplotlib and seaborn for visualization
- Larger figure size (14x7) for better visibility

### 2. Spearman Rank Correlation
- **Non-parametric** alternative to Pearson correlation
- Based on ranks rather than actual values
- Measures monotonic relationships (not just linear)
- Range: -1 to +1 (same as Pearson)
- **SciPy**: `spearmanr(x, y)` returns coefficient and p-value

### 3. Chi-square Test for Independence
- Tests if two categorical variables are independent
- **Null hypothesis**: Variables are independent
- **Alternative hypothesis**: Variables are associated
- **SciPy**: `chi2_contingency(table.values)` returns:
  - `chi2`: Chi-square statistic
  - `p`: P-value
  - `dof`: Degrees of freedom
  - `expected`: Expected frequencies

### 4. Crosstab for Chi-square
- **`pd.crosstab()`**: Creates contingency table
- Required input for chi-square test
- Shows observed frequencies

## Code Breakdown

```python
# Spearman correlation
from scipy.stats import spearmanr
cyl = cars['cyl']
vs = cars['vs']
am = cars['am']
gear = cars['gear']

spearmanr_coefficient, p_value = spearmanr(cyl, vs)
print('Spearman Rank Correlation Coefficient %0.3f' % (spearmanr_coefficient))
# Output: -0.814 (strong negative rank correlation)

# Chi-square test
from scipy.stats import chi2_contingency
table = pd.crosstab(cyl, am)
chi2, p, dof, expected = chi2_contingency(table.values)
print('Chi-square Statistic % 0.3f p_value %0.3f' % (chi2, p))
# Output: Chi-square Statistic 8.741 p_value 0.013
```

## Important Notes
- **Spearman** is robust to outliers and non-normal distributions
- **Spearman** measures monotonic relationships (increasing/decreasing trends)
- **Chi-square** requires categorical data
- **P-value < 0.05**: Reject null hypothesis (variables are associated)
- **P-value >= 0.05**: Fail to reject null (no evidence of association)

## Use Cases
- When data doesn't meet normality assumptions
- Ordinal data analysis
- Categorical variable relationships
- Non-linear but monotonic relationships
- Robust statistical analysis

## Spearman vs Pearson
- **Pearson**: Assumes linear relationship, normal distribution
- **Spearman**: No distribution assumptions, measures monotonic relationships
- Use Spearman when:
  - Data is ordinal
  - Non-normal distribution
  - Non-linear but monotonic relationship
  - Outliers present

## Chi-square Test Interpretation
- **Chi-square statistic**: Measures deviation from independence
- **P-value**: Probability of observing this result if variables are independent
- **Expected frequencies**: What we'd expect if variables were independent
- **Degrees of freedom**: (rows-1) × (columns-1)

## Example Results from Notebook
- cyl vs vs: Spearman = -0.814, Chi-square p = 0.000 (strong association)
- cyl vs am: Spearman = -0.522, Chi-square p = 0.013 (moderate association)
- cyl vs gear: Spearman = -0.564, Chi-square p = 0.001 (moderate association)

## Best Practices
- Use Spearman for ordinal or non-normal data
- Use Chi-square for categorical variables
- Check assumptions before choosing test
- Interpret p-values in context
- Consider effect size, not just significance

