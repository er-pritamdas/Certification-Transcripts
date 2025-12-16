# 08_04e: Real-Time Charts in Streamlit

## Overview
This notebook demonstrates creating real-time, updating charts in Streamlit, including a growing line chart that updates dynamically and matplotlib integration for static plots.

## Key Concepts

### 1. Real-Time Data Generation
- **`np.random.randn(1,1)`**: Generates random data point
- **Loop**: Continuously generates new data
- **Time delay**: `time.sleep(0.05)` creates update interval

### 2. Growing Line Chart
- **`st.line_chart(rows)`**: Creates initial chart
- **`.add_rows(new_rows)`**: Adds new data to existing chart
  - Updates chart in real-time
  - Maintains chart history
- **Incremental updates**: Each iteration adds one data point

### 3. Data Accumulation
- **`rows = new_rows`**: Updates base data
- **`new_rows = rows[0] + np.random.randn(1,1)`**: Adds random increment
- Creates cumulative/trending effect

### 4. Matplotlib Static Plot
- **`np.random.rand(10)`**: Generates 10 random values
- **`ax.plot(values)`**: Creates line plot
- **`st.pyplot(fig)`**: Displays static plot
- Shows final state, not updating

### 5. Time Module
- **`import time`**: For adding delays
- **`time.sleep(0.05)`**: Pauses execution (50 milliseconds)
- Controls update frequency

## Code Breakdown

```python
import time
import numpy as np
import pandas as pd
import streamlit as st
import matplotlib.pyplot as plt

# Initialize with random data
rows = np.random.randn(1,1)

# Create growing line chart
'Growing Line Chart:'
chart = st.line_chart(rows)

# Update chart in loop
for i in range(1, 100):
    new_rows = rows[0] + np.random.randn(1,1)  # Add random increment
    chart.add_rows(new_rows)  # Add to chart
    rows = new_rows  # Update base
    time.sleep(0.05)  # Delay for visibility

# Static matplotlib plot
values = np.random.rand(10)
'matplotlibs Line Chart:'
fig, ax = plt.subplots()
ax.plot(values)
st.pyplot(fig)
```

## Important Notes
- **`.add_rows()`**: Method to update Streamlit charts dynamically
- **Real-time updates**: Chart updates as loop executes
- **Performance**: `time.sleep()` controls update speed
- **Data format**: Must match original chart data structure
- **Loop execution**: Runs during app execution (blocks other code)

## Use Cases
- Live data monitoring
- Real-time dashboards
- Streaming data visualization
- Sensor data display
- Progress tracking

## Real-Time Chart Features
- **Automatic scaling**: Chart adjusts to data range
- **History preservation**: Previous data points remain visible
- **Smooth updates**: New points append seamlessly
- **Interactive**: Users can zoom/pan during updates

## Update Patterns
- **Incremental**: Add one point at a time
- **Batch**: Add multiple points
- **Replacement**: Replace entire dataset
- **Append**: Add to existing data

## Performance Considerations
- **Update frequency**: Balance between responsiveness and performance
- **Data size**: Large datasets may slow updates
- **Sleep duration**: Shorter = faster updates, more CPU usage
- **Chart type**: Line charts are efficient for real-time

## Best Practices
- Use appropriate update intervals
- Limit data history if needed
- Provide user controls (start/stop)
- Handle errors gracefully
- Consider data source limitations

## Alternative Approaches
- **`st.empty()`**: Create placeholder, update with new chart
- **Session state**: Store data across reruns
- **Background threads**: For non-blocking updates
- **External data sources**: Connect to APIs, databases

