Much thanks to Manny Gimond for providing guidance and [tutorials](https://sites.google.com/colby.edu/mgimond-arcgis-pro/) throughout this project.
# Load cleaned data and necessary files into ArcGIS Pro
***
We currently have 4 cleaned browntail datasets that we are working with. Begin by uploading the files onto the filer under `\Research\GIS\Departments\ENVS\Tom\Moths` All GIS work will be done under the `Moths` directory. 

* Bartlett 2021 
* Bartlett 2022
* Citizen 2021
* MSFS 2021

Additionally, we have 
* Landcover raster for Waterville
* City parcel polygon layer for Waterville
* Waterville boundary line layer for Waterville
* Roads line layer for Waterville

Loading in the datasets as [X Y Point Data](https://sites.google.com/colby.edu/mgimond-arcgis-pro/intro-to-arcgis-pro?authuser=0#h.vse37yloopxh). GIS will convert the data into .shp files that we can use.  

<img src="figs/bartlett_2021_point.png" width = 400x>

# Project data into same coordinates for analysis
***
The GeoPy Nomatim we used in Python mapped all of the datapoints using the WGS84 coordinate system. We have to convert the points into 

# Add light pollution values to Parcel Data
***

# Calculate Density and Euclidean Distance to tree rasters
***

# Reclassify Density and Distance Rasters
***

# Sum Rasters to create an index
***