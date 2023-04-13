Much thanks to Manny Gimond for providing guidance and [tutorials](https://sites.google.com/colby.edu/mgimond-arcgis-pro/) throughout this project.

# Load cleaned data and necessary files into ArcGIS Pro

We currently have 4 cleaned browntail datasets that we are working with. Begin by uploading the files onto the filer under `\Research\GIS\Departments\ENVS\Tom\Moths` All GIS work will be done under the `Moths` directory. 

* Bartlett 2021 **(Do we want to do anything with Dbh 1?)**
* Bartlett 2022 **(Do we want to do anything with Dbh 1?)**
* Citizen 2021
* MSFS 2021

Additionally, we have 
* Landcover raster for Waterville
* City parcel polygon layer for Waterville
* Waterville boundary line layer for Waterville
* Roads line layer for Waterville

**Waterville Boundary, Parcel, and Roads Layers**

<img src="https://github.com/carriemn00/browntailmoth/blob/main/figs/waterville_parcels_roads.png" width="500" height="500">

***

Loading in the datasets as [X Y Point Data](https://sites.google.com/colby.edu/mgimond-arcgis-pro/intro-to-arcgis-pro?authuser=0#h.vse37yloopxh). GIS will convert the data into .shp files that we can use.  

# Project data into same coordinates for analysis

The GeoPy Nomatim we used in Python mapped all of the datapoints using the WGS84 coordinate system. We have to convert the points into the same coordinate system as the map (NAD 1983). We do this by [projecting](https://pro.arcgis.com/en/pro-app/latest/help/mapping/properties/specify-a-coordinate-system.htm) each point layer into new coordinates. We can now work with our point  without having to worry about differences in coordinates messing up our calculations.


**Bartlett 2021**: Points colored by tree type (ornamental, fruiting/flowering, bush); Points sized by observed BTM nests

<img src="https://github.com/carriemn00/browntailmoth/blob/main/figs/bartlett_2021_point.png" width="500" height="500">

***

**Bartlett 2022**: Points colored by tree type (ornamental, fruiting/flowering, bush); Points sized by observed BTM nests

<img src="https://github.com/carriemn00/browntailmoth/blob/main/figs/bartlett_2022_point.png" width="500" height="500">

***

**Citizen 2021**: Points colored by tree type (ornamental, fruiting/flowering, bush)

<img src="https://github.com/carriemn00/browntailmoth/blob/main/figs/citizen_2021_point.png" width="500" height="500">

***

**MSFS 2021**: Points colored by tree type (ornamental, fruiting/flowering, bush)

<img src="https://github.com/carriemn00/browntailmoth/blob/main/figs/msfs_2021_point.png" width="500" height="500">

***

# Add light pollution values to Parcel Data

We are interested in the effect of light pollution on brown tail moth population in an area. However, we do not have high quality light pollution data for Waterville, since there does not yet exist any maps with high quality resolution. Thus, we will attempt to create a light pollution index using the city parcel data as a proxy. We use [this tutorial](https://mgimond.github.io/ArcGIS_tutorials/Create_human_influence_index_map.htm) of creating a Human Influence Index Map as a model. We begin by arbitrarily "scoring" each type of land parcel on a scale of 1-3 in terms of light pollution. **(Check in with Thom about different ways to score and look into previous studies of light pollution scoring).**

| Parcel Type      | Light Pollution Value |
| ----------- | ----------- |
| Airport      | 3     |
| Bank   | 2        |
| Churches   | 2        |
| Clubs/Lodges   | 2        |
| Commercial   | 3        |
| Firestation   | 3        |
| Government   | 2        |
| Health Club   | 3        |
| Hospitals   | 3        |
| Library   | 2        |
| Lodging   | 2        |
| Military   | 3        |
| Outbuildings   | 1        |
| Residential   | 2        |
| Restaurant   | 3        |
| School/College   | 3        |
| Vacant Land   | 1        |

We then [edit the attribute table](https://sites.google.com/colby.edu/mgimond-arcgis-pro/editing-attribute-tables?authuser=0#h.bb7x00gszbdb) for the Waterville Parcel Layer to add in the Light Pollution column as a field. We will use these scores in this layer to help generate our final index score for each parcel. 

<img src="https://github.com/carriemn00/browntailmoth/blob/main/figs/parcel_attribute_table.PNG" width="500" height="500">

# Calculate Density and Euclidean Distance to tree rasters
We do not have reliable nest counts for the Citizen and MSFS datasets. Therefore, we will use the [Euclidean Distance Tool](https://sites.google.com/colby.edu/mgimond-arcgis-pro/map-algebra-global-operations) in the Spatial Analysis extension. The Euclidean Distance Tool will calculate the distance from each point in the map of Waterville to the nearest BTM infected tree. 

We use the following parameters in our calculations:
  -  Remember to set `Output Coordinates` to `NAD 1983` and set the `extent` and `mask` to `Waterville_boundary`!


**Citizen 2021 Euclidean Distance to Tree Raster**

<img src="https://github.com/carriemn00/browntailmoth/blob/main/figs/citizen_2021_dist2tree.png" width="500" height="500">

The Bartlett datasets give us quantitative data for how many brown tail moth nests are in each tree surveyed. We would like to use this in our calculations. Therefore, we will the [point density tool](https://sites.google.com/colby.edu/mgimond-arcgis-pro/point-pattern-analysis#h.p_BSm4eulHQn-J) to quantify areas of BTM infestation. Trees with greater counts of BTMs will be weighted more than trees with less counts. 

We use the following parameters in our calculations:
  - `Population field = obs_btm`
  -  `Output cell size = 10`
  -  `Radius = 300 sq meters`
  -  Remember to set `Output Coordinates` to `NAD 1983` and set the `extent` and `mask` to `Waterville_boundary`!

**Bartlett 2022 Density Raster**

<img src="https://github.com/carriemn00/browntailmoth/blob/main/figs/bartlett_2022_density.png" width="500" height="500">

# Reclassify Density and Distance Rasters

We must reclassify the values generated in the Distance and Density rasters into numeric values we can use to sum into our final index layer.

**Bartlett 2021 Reclassified Density Layer** 

<img src="https://github.com/carriemn00/browntailmoth/blob/main/figs/bartlett_2021_reclass_density.png" width="500" height="500">

***

**Bartlett 2022 Reclassified Density Layer**

<img src="https://github.com/carriemn00/browntailmoth/blob/main/figs/bartlett_2022_reclass_density.png" width="500" height="500">

***

**Citizen 2021 Reclassified Distance Layer**

<img src="https://github.com/carriemn00/browntailmoth/blob/main/figs/citizen_2021_reclass_distance.png" width="500" height="500">

***

**MSFS 2021 Reclassified Distance Layer**

<img src="https://github.com/carriemn00/browntailmoth/blob/main/figs/msfs_2021_reclass_distance.png" width="500" height="500">

***

# Sum Rasters to create an index
**WIP Index Raster**: This raster is the sum of both the density and distance rasters showing the overall population of BTM affected trees. The parcel/ light pollution data has not yet been added in. 

<img src="https://github.com/carriemn00/browntailmoth/blob/main/figs/2021_index.png" width="500" height="500">

# Automate process using ArcGIS Model Builder

<img src="https://github.com/carriemn00/browntailmoth/blob/main/figs/model.PNG">

https://www.arcgis.com/apps/dashboards/8f2931a691374ac9853636e71cbb1f40 