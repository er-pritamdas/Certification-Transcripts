# 08_05e: Advanced Visualizations in Streamlit

## Overview
This notebook demonstrates creating more advanced visualizations in Streamlit using matplotlib, including grouped bar charts and pie charts with custom styling and formatting.

## Key Concepts

### 1. Data Preparation
- **Lists for categories**: `animals = ['cat', 'cow', 'dog', 'goat']`
- **Multiple data series**: Heights and weights for comparison
- Simple data structure for demonstration

### 2. Grouped Bar Chart
- **`plt.subplots()`**: Creates figure and axes
- **`np.arange(len(heights))`**: Creates x-axis positions
- **`width = 0.40`**: Bar width for grouping
- **Side-by-side bars**: 
  - `x-0.2`: Left bars (heights)
  - `x+0.2`: Right bars (weights)
- **Colors**: Different colors for each series
- **Legend**: `ax.legend(['height', 'weight'])`
- **X-axis labels**: `ax.set_xticklabels(animals)`

### 3. Pie Chart with Customization
- **`explode`**: Separates slices from center
  - `[0.2, 0.1, 0.1, 0.1]`: First slice (cat) explodes more
- **`autopct='%1.1f%%'`**: Shows percentages with 1 decimal
- **`shadow=True`**: Adds shadow effect
- **`ax.axis('equal')`**: Makes pie circular (not elliptical)

### 4. Multiple Plots
- Creates two separate figures
- Both displayed with `st.pyplot()`
- Can be arranged in columns or rows

## Code Breakdown

```python
import pandas as pd
import numpy as np
import streamlit as st
import matplotlib.pyplot as plt

# Data
animals = ['cat', 'cow', 'dog', 'goat']
heights = [30, 150, 80, 60]
weights = [5, 400, 40, 50]

# Grouped bar chart
fig, ax = plt.subplots()
x = np.arange(len(heights))  # [0, 1, 2, 3]
width = 0.40

# Plot bars side by side
ax.bar(x-0.2, heights, width, color='red')      # Left bars
ax.bar(x+0.2, weights, width, color='orange')   # Right bars

# Customize
ax.legend(['height', 'weight'])
ax.set_xticks(x)
ax.set_xticklabels(animals)

st.pyplot(fig)

# Pie chart with customization
explode = [0.2, 0.1, 0.1, 0.1]  # Explode first slice more
plot_pie, ax = plt.subplots()
ax.pie(heights, 
       explode=explode, 
       labels=animals, 
       autopct='%1.1f%%', 
       shadow=True)
ax.axis('equal')  # Make it circular
st.pyplot(plot_pie)
```

## Important Notes
- **Grouped bars**: Use offset x-positions for side-by-side display
- **Bar width**: Should be less than 1.0 for spacing
- **Explode parameter**: List matching data length
- **Autopct format**: `'%1.1f%%'` = 1 decimal, percentage sign
- **Axis equal**: Important for pie charts to be circular

## Use Cases
- Comparing multiple metrics
- Showing proportions
- Data presentation
- Dashboard visualizations
- Reporting

## Bar Chart Customization
- **Colors**: Specify per series
- **Width**: Control bar thickness
- **Position**: Offset for grouping
- **Labels**: Custom x-axis labels
- **Legend**: Identify series

## Pie Chart Options
- **Explode**: Highlight specific slices
- **Colors**: Custom color schemes
- **Labels**: Category names
- **Autopct**: Percentage format
- **Shadow**: 3D effect
- **Startangle**: Rotation angle

## Advanced Techniques
```python
# Custom colors
colors = ['#ff9999', '#66b3ff', '#99ff99', '#ffcc99']
ax.pie(values, colors=colors)

# Start angle
ax.pie(values, startangle=90)  # Start at top

# Donut chart
ax.pie(values, wedgeprops=dict(width=0.5))
```

## Best Practices
- Use appropriate chart types for data
- Group related data together
- Use consistent color schemes
- Label clearly
- Consider accessibility (colorblind-friendly)
- Keep charts uncluttered

## Layout Options
- **Columns**: `st.columns(2)` for side-by-side
- **Tabs**: `st.tabs()` for organization
- **Expander**: `st.expander()` for collapsible sections

