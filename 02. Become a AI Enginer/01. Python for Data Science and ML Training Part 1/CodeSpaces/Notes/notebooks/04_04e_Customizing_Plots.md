# 04_04e: Customizing Plots

## Overview
This notebook demonstrates advanced plot customization techniques including colors, line styles, markers, and using seaborn for styling.

## Key Concepts

### 1. Configuration
- **`%matplotlib inline`**: Magic command for Jupyter - displays plots inline
- **`rcParams['figure.figsize']`**: Sets default figure size (width, height in inches)
- **`sb.set_style('whitegrid')`**: Sets seaborn style theme

### 2. Bar Chart Customization
- **Width**: `width=wide` - Controls bar width (can be list for variable widths)
- **Color**: `color='salmon'` or `color=['list']` - Sets bar colors
- **Alignment**: `align='center'` - Aligns bars

### 3. Line Plot Colors
- **Single color**: `color='darkgray'`
- **Multiple colors**: `color=['darkgray', 'lightsalmon', 'powderblue']`
- Applied when plotting multiple series

### 4. Pie Chart Colors
- **Color themes**: List of color codes (hex, named colors)
- Example: `['#A9A9A9', '#FFA07A', '#B0E0E6', '#FFE4C4', '#BDB76B']`

### 5. Line Styles
- **`ls='solid'`**: Solid line (default)
- **`ls='--'`**: Dashed line
- **`ls='-.'`**: Dash-dot line
- **`ls=':'`**: Dotted line
- **`lw=5`**: Line width (thickness)

### 6. Markers
- **`marker='1'`**: Downward-pointing triangle
- **`marker='+'`**: Plus sign
- **`mew=20`**: Marker edge width
- Common markers: `'.'`, `'o'`, `'s'`, `'^'`, `'v'`, `'*'`, `'+'`, `'x'`

## Code Breakdown

```python
# Configure plot settings
%matplotlib inline
rcParams['figure.figsize'] = 5, 4
sb.set_style('whitegrid')

# Custom bar chart
wide = [0.5, 0.5, 0.5, 0.9, 0.9, 0.9, 0.5, 0.5, 0.5]
color = ['salmon']
plt.bar(x, y, width=wide, color=color, align='center')

# Multiple colors for line plot
color_theme = ['darkgray', 'lightsalmon', 'powderblue']
df.plot(color=color_theme)

# Custom pie chart colors
color_theme = ['#A9A9A9', '#FFA07A', '#B0E0E6', '#FFE4C4', '#BDB76B']
plt.pie(z, colors=color_theme)

# Custom line styles
plt.plot(x, y, ls='solid', lw=5)
plt.plot(x1, y1, ls='--', lw=10)

# Markers
plt.plot(x, y, marker='1', mew=20)
plt.plot(x1, y1, marker='+', mew=15)
```

## Important Notes
- Seaborn styles affect all subsequent matplotlib plots
- Color can be specified as names, hex codes, or RGB tuples
- Line width (`lw`) and marker edge width (`mew`) are in points
- Multiple series can have different colors, styles, and markers
- Variable bar widths can emphasize certain data points

## Use Cases
- Creating publication-quality visualizations
- Emphasizing specific data points
- Improving plot readability
- Matching brand/theme colors
- Differentiating multiple series

## Seaborn Styles
- `'whitegrid'`: White background with grid
- `'darkgrid'`: Dark background with grid
- `'white'`: White background, no grid
- `'dark'`: Dark background, no grid
- `'ticks'`: Minimal style with ticks

## Color Resources
- Named colors: 'red', 'blue', 'salmon', etc.
- Hex codes: '#FF5733', '#33FF57', etc.
- RGB tuples: (0.5, 0.3, 0.8)
- Seaborn palettes: `sns.color_palette()`

## Best Practices
- Use consistent color schemes across related plots
- Choose colors that are colorblind-friendly
- Use line styles and markers to differentiate series when printing in black/white
- Test plots in both color and grayscale if needed for publications

