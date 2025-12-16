# 08_03e: Basic Charts in Streamlit

## Overview
This notebook demonstrates how to create various types of charts in Streamlit, including line charts, bar charts, and pie charts using both Streamlit's built-in chart functions and matplotlib integration.

## Key Concepts

### 1. Imports
- **`pandas`**: For data manipulation
- **`numpy`**: For generating random data
- **`streamlit`**: Main Streamlit library
- **`matplotlib.pyplot`**: For custom plots

### 2. Creating Sample Data
- **`pd.DataFrame(np.random.randint(30, size=(30, 3)), columns=col_names)`**
  - Creates DataFrame with 30 rows and 3 columns
  - Random integers from 0 to 29
  - Column names: "column1", "column2", "column3"

### 3. Streamlit Built-in Charts
- **`st.line_chart(data)`**: Creates interactive line chart
  - Automatically handles DataFrame
  - Interactive zooming and panning
- **`st.bar_chart(data)`**: Creates interactive bar chart
  - Each column becomes a series
  - Automatic styling

### 4. Matplotlib Integration
- **`plt.subplots()`**: Creates figure and axes
- **`ax.pie(values, labels=labels)`**: Creates pie chart
- **`st.pyplot(fig)`**: Displays matplotlib figure in Streamlit
  - Converts matplotlib plot to Streamlit display

### 5. Displaying Text
- **String literals**: Can be written directly (auto-displayed)
- **`'line graph:'`**: Simple text label
- Streamlit automatically renders strings

## Code Breakdown

```python
import pandas as pd
import numpy as np
import streamlit as st
import matplotlib.pyplot as plt

# Create sample data
col_names = ["column1","column2","column3"]
data = pd.DataFrame(np.random.randint(30, size=(30, 3)), columns=col_names)

# Streamlit line chart
'line graph:'
st.line_chart(data)

# Streamlit bar chart
'bar graph:'
st.bar_chart(data)

# Matplotlib pie chart
animals = ['cat', 'cow', 'dog']
heights = [30, 150, 80]

'pie chart:'
fig, ax = plt.subplots()
ax.pie(heights, labels=animals)
st.pyplot(fig)
```

## Important Notes
- **Streamlit charts**: Interactive, automatic styling, easy to use
- **Matplotlib charts**: More control, custom styling, requires figure object
- **String display**: Any string in script is automatically displayed
- **Data format**: Streamlit charts work best with DataFrames
- **Matplotlib display**: Must use `st.pyplot(fig)`, not `plt.show()`

## Use Cases
- Data visualization dashboards
- Quick chart creation
- Interactive data exploration
- Reporting and presentations
- Data analysis apps

## Streamlit Chart Types
- **`st.line_chart()`**: Line plots
- **`st.bar_chart()`**: Bar charts
- **`st.area_chart()`**: Area charts
- **`st.scatter_chart()`**: Scatter plots (newer versions)

## Matplotlib Integration
- Create figure and axes: `fig, ax = plt.subplots()`
- Plot on axes: `ax.plot()`, `ax.bar()`, `ax.pie()`, etc.
- Display in Streamlit: `st.pyplot(fig)`
- **Important**: Don't use `plt.show()` in Streamlit

## Best Practices
- Use Streamlit charts for quick, interactive visualizations
- Use matplotlib for custom, publication-quality plots
- Ensure data is in correct format (DataFrame for Streamlit charts)
- Label charts clearly with text
- Test interactivity of Streamlit charts

## Chart Comparison
- **Streamlit charts**: 
  - Pros: Interactive, easy, automatic styling
  - Cons: Limited customization
- **Matplotlib charts**:
  - Pros: Full control, publication-quality
  - Cons: Not interactive, more code

