# 04_01e: Introduction to Matplotlib and Seaborn Libraries

## Overview
This notebook introduces the matplotlib and seaborn visualization libraries, demonstrating basic bar charts, line plots, and pie charts using both libraries.

## Key Concepts

### 1. Library Installation
- Installs matplotlib and seaborn using pip
- Both libraries are already installed in the environment

### 2. Import Statements
- `matplotlib.pyplot as plt`: Main plotting interface
- `seaborn as sns`: Statistical visualization library built on matplotlib
- `DataFrame from pandas`: For creating sample data

### 3. Sample Data
- Creates a DataFrame with names, ages, genders, and ranks
- Used for demonstration purposes

### 4. Bar Charts
- **Matplotlib**: `plt.bar(x, y)` with manual labels and title
- **Seaborn**: `sns.barplot(data=df, x='names', y='age')` - More concise syntax

### 5. Line Plots
- **Matplotlib**: `plt.plot(x, y)` with manual labels
- **Seaborn**: `sns.lineplot(data=df, x='names', y='age')` - Simplified syntax

### 6. Pie Charts
- **Matplotlib**: `plt.pie(values, labels=labels)` with title
- **Seaborn**: Uses matplotlib's pie chart with seaborn color palettes
  - `sns.color_palette('pastel')` for color schemes

## Code Breakdown

```python
# Bar Chart - Matplotlib
plt.bar(df['names'], df['age'])
plt.xlabel('Names')
plt.ylabel('Age')
plt.title('Comparing Ages')
plt.show()

# Bar Chart - Seaborn
plot = sns.barplot(data=df, x='names', y='age')
plot.set_title("Comparing Ages")
plt.show()

# Line Plot - Matplotlib
plt.plot(df['names'], df['age'])
plt.xlabel('Names')
plt.ylabel('Age')
plt.title('Comparing Ages')
plt.show()

# Line Plot - Seaborn
plot = sns.lineplot(data=df, x='names', y='age')
plt.show()

# Pie Chart - Matplotlib
plt.pie(df['age'], labels=df['names'])
plt.title("Age Comparison")
plt.show()

# Pie Chart with Seaborn colors
colors = sns.color_palette('pastel')[0:5]
plt.pie(df['age'], labels=df['names'], colors=colors)
plt.show()
```

## Important Notes
- Seaborn provides more concise syntax and better default styling
- Matplotlib offers more control over individual plot elements
- `plt.show()` is needed to display plots in some environments
- Seaborn color palettes can be used with matplotlib functions
- Seaborn automatically handles some formatting (grids, colors, etc.)

## Use Cases
- Quick data visualization
- Comparing categorical data (bar charts)
- Showing trends over time (line plots)
- Displaying proportions (pie charts)
- Exploratory data analysis

## Key Differences: Matplotlib vs Seaborn
- **Matplotlib**: Lower-level, more control, more verbose
- **Seaborn**: Higher-level, statistical plots, better defaults, less code
- **Best Practice**: Use seaborn for statistical plots, matplotlib for custom visualizations

