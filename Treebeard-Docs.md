# Overview
Stuff about plugin here / opensource / designed for QGIS  or ArcGIS

## Setup and Installation
How to download and install with proper environment -- plugin should maybe come with dependencies installed

## Usage Guidelines
What types of data the plugin is designed to work with - spatial and computing limitations - suggested use

## Features and Methods
What the plugin is able to do and output.  List main features along with additional functionality

### LASPY
https://laspy.readthedocs.io/en/latest/

Python library for lidar LAS/LAZ IO

Sample from ChatGPT to read in LAS file and create a DEM using LIDAR first return.

```python
import numpy as np
import laspy
from scipy.interpolate import griddata

# Load the LAS file
in_file_path = "input_file.las"
in_las = laspy.read(in_file_path)

# Filter out first returns
first_returns = in_las.points[in_las.return_num == 1]

# Extract X, Y, and Z coordinates
x_coords = first_returns['point']['X']
y_coords = first_returns['point']['Y']
z_coords = first_returns['point']['Z']

# Define grid parameters
xmin, xmax = np.min(x_coords), np.max(x_coords)
ymin, ymax = np.min(y_coords), np.max(y_coords)
grid_resolution = 1.0  # Change this according to your desired resolution

# Create meshgrid
x_grid, y_grid = np.meshgrid(np.arange(xmin, xmax, grid_resolution),
                              np.arange(ymin, ymax, grid_resolution))

# Interpolate Z values to create DEM
dem = griddata((x_coords, y_coords), z_coords, (x_grid, y_grid), method='linear')

# Save DEM to a file
np.save('dem.npy', dem)
```

### Spatial heterogeneity algorithms

### Clustering and Sorting

### Exporting and Saving Outputs
