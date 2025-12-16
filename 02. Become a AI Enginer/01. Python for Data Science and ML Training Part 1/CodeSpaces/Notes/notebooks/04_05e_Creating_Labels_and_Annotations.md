# 04_05e: Creating Labels and Annotations

## Overview
This notebook demonstrates how to add labels, titles, legends, and annotations to matplotlib plots using both functional and object-oriented approaches.

## Key Concepts

### 1. Configuration
- **`rcParams['figure.figsize']`**: Sets figure size to 12x4 inches
- **`sns.set_style('whitegrid')`**: Applies seaborn styling

### 2. Functional Method (Simple)
- **`plt.xlabel()`**: Sets x-axis label
- **`plt.ylabel()`**: Sets y-axis label
- **`plt.title()`**: Sets plot title
- **`plt.legend()`**: Adds legend with labels

### 3. Object-Oriented Method (Advanced)
- **`ax.set_xlabel()`**: Sets x-axis label
- **`ax.set_ylabel()`**: Sets y-axis label
- **`ax.set_title()`**: Sets plot title
- **`ax.set_xticks()`**: Sets tick positions
- **`ax.set_xticklabels()`**: Sets tick labels with rotation
- **`ax.legend()`**: Adds legend

### 4. Pie Chart Labels
- **`labels=veh_type`**: Adds labels to pie chart segments
- Labels correspond to data order

### 5. Annotations
- **`ax.annotate()`**: Adds text annotation with arrow
  - `xy=(x, y)`: Point to annotate (data coordinates)
  - `xytext=(x, y)`: Text position (data coordinates)
  - `arrowprops=dict()`: Arrow properties (color, style, shrink)

## Code Breakdown

```python
# Functional method - simple labels
plt.bar(x,y)
plt.xlabel('your x-axis label')
plt.ylabel('your y-axis label')

# Pie chart with labels
z = [1,2,3,4,0.5]
veh_type = ['bicycle', 'motorbike','car','van','stroller']
plt.pie(z, labels=veh_type)
plt.legend(veh_type, loc='best')
plt.show()

# Object-oriented method - advanced customization
fig = plt.figure()
ax = fig.add_axes([.1,.1,1,1])
mpg.plot()
ax.set_xticks(range(32))
ax.set_xticklabels(cars.car_names, rotation=60, fontsize='medium')
ax.set_title('Miles Per Gallon of Cars in mtcars')
ax.set_xlabel('car names')
ax.set_ylabel('miles/gal')
ax.legend(loc='best')

# Annotation
ax.annotate('Toyota Corolla', 
            xy=(19,33.9),           # Point to annotate
            xytext=(21,35),         # Text position
            arrowprops=dict(facecolor='black', shrink=0.05))
```

## Important Notes
- Functional method is simpler but less flexible
- Object-oriented method allows more control
- `rotation=60` rotates x-axis labels for readability
- `fontsize` can be: 'small', 'medium', 'large', or numeric
- `loc='best'` automatically places legend in best location
- Annotations use data coordinates, not figure coordinates

## Use Cases
- Making plots self-explanatory
- Highlighting specific data points
- Creating publication-ready figures
- Improving plot readability
- Adding context to visualizations

## Legend Locations
- `'best'`: Automatic best location
- `'upper right'`, `'upper left'`
- `'lower right'`, `'lower left'`
- `'center'`, `'right'`, `'left'`
- Numeric codes: 0-10 for specific positions

## Annotation Arrow Properties
```python
arrowprops=dict(
    facecolor='black',      # Arrow color
    shrink=0.05,            # Shrink arrow
    width=2,                 # Arrow width
    headwidth=10,            # Arrow head width
    headlength=10            # Arrow head length
)
```

## Best Practices
- Always label axes and add titles
- Rotate x-axis labels if they're long
- Use annotations sparingly to highlight key points
- Choose legend location that doesn't obscure data
- Use consistent font sizes across related plots

