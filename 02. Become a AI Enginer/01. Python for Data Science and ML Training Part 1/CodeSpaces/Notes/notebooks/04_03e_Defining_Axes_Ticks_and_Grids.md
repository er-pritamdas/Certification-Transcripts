# 04_03e: Defining Axes, Ticks, and Grids

## Overview
This notebook demonstrates how to customize matplotlib plots by controlling axes limits, tick marks, and grid display using the object-oriented approach.

## Key Concepts

### 1. Figure and Axes Objects
- **`plt.figure()`**: Creates a new figure object
- **`fig.add_axes([left, bottom, width, height])`**: Creates axes with specific position and size
  - Coordinates are in figure units (0 to 1)
  - `[.1, .1, 1, 1]` means: left=10%, bottom=10%, width=100%, height=100%

### 2. Setting Axis Limits
- **`ax.set_xlim([min, max])`**: Sets x-axis range
- **`ax.set_ylim([min, max])`**: Sets y-axis range
- Controls the visible range of data

### 3. Setting Tick Marks
- **`ax.set_xticks([list])`**: Sets positions of x-axis tick marks
- **`ax.set_yticks([list])`**: Sets positions of y-axis tick marks
- Custom tick positions for better readability

### 4. Adding Grid
- **`ax.grid()`**: Adds grid lines to the plot
- Helps with reading values from the plot
- Can be customized with parameters

### 5. Subplots
- **`plt.subplots(rows, cols)`**: Creates multiple plots in one figure
- Returns figure and axes objects
- `(1,2)` creates 1 row, 2 columns (side by side)

## Code Breakdown

```python
# Create figure and axes
fig = plt.figure()
ax = fig.add_axes([.1,.1,1,1])  # [left, bottom, width, height]
ax.plot(x,y)

# Set axis limits
ax.set_xlim([1,9])
ax.set_ylim([0,5])

# Set custom tick marks
ax.set_xticks([0,1,2,3,4,5,6,8,9,10])
ax.set_yticks([0,1,2,3,4,5])

# Add grid
ax.grid()
ax.plot(x,y)

# Multiple subplots
fig, (ax1, ax2) = plt.subplots(1,2)
ax1.plot(x)
ax2.plot(x,y)
```

## Important Notes
- Object-oriented approach gives more control than functional approach
- Axes coordinates are in figure units (0.0 to 1.0)
- Setting limits can crop or zoom into specific data ranges
- Custom ticks allow precise control over axis labels
- Grid makes it easier to read values from plots
- Subplots allow comparing multiple visualizations side by side

## Use Cases
- Customizing plot appearance
- Focusing on specific data ranges
- Creating publication-quality figures
- Comparing multiple datasets
- Improving plot readability

## Grid Customization Options
```python
ax.grid(True)              # Show grid
ax.grid(False)             # Hide grid
ax.grid(alpha=0.5)         # Transparency
ax.grid(color='gray')      # Color
ax.grid(linestyle='--')    # Line style
```

## Best Practices
- Use object-oriented approach for complex customizations
- Set appropriate axis limits to highlight important data
- Use grids for plots where precise value reading is important
- Subplots are useful for comparing related visualizations

