# ModelBuilder Workflow
We will use ModelBuilder to automate the geoprocessing workflow of our data. ModelBuilder allows us to easily document our process in a visual format while also giving us flexibility in how we change variables/parameters of a geoprocess in the model without messing up other the geoprocesses that will feed into our final index. 

Here is the finalized structure for our 2021 Browntail Index:
<img src="https://github.com/carriemn00/browntailmoth/blob/main/figs/lightpolmodel.png">

Notice that we feed in 6 variables into the model (`Citizen 2022` dataset is also listed but not used in the model since this is a 2021 index). 
* `Landcover2004` - A raster categorizing areas of land over the state of Maine into different colored by area type. We are interested primarily in **Deciduous Forest** landcover areas. 
* 'roads' - A shapefile containing all roads in the city of Waterville. 
* `Waterville_parcels` - A shapefile categorizing all parcels of land in Waterville colored by parcel type. 
* `msfs_2021` - Our cleaned dataset from the 2021 Maine State Forestry Service survey. 
* `citizen_2021` - Our cleaned dataset from the 2021 Citizen survey.
* `bartlett_2021` - Our cleaned dataset from the 2021 Bartlett Arborists survey. 
* `bartlett_2022` - Our cleaned dataset from the 2022 Bartlett Arborists survey. **Remember, we have this dataset, but it is not used in any way in the calculation of the 2021 index!**

We will follow each of these variables workflow individually. The output of each of the processed variables feeds into the final `2021_index` for our model. 

# Landcover
The `Landcover2004` raster divides the state of Maine into pixels colored by land type. Here is what it looks like for the area surrounding Waterville. 

<img src="https://github.com/carriemn00/browntailmoth/blob/main/figs/landcover2004_waterville.png" width = "400">
<img src="https://github.com/carriemn00/browntailmoth/blob/main/figs/landcover2004_waterville_legend.png" width = "300">

## Reclassify 
The 2021 index map has values which are unitless (i.e. it does not have traditional units of length, mass or time). This is because we are comparing different environmental variables (distance to roads, number of infected trees, etc.) each with different units, on a similar scale. We therefore need to convert each category of values to a common scale using the Reclassification tool. 

We will rescore the Landcover2004 layer according to what tree types are **most susceptible to BTM infestation.** According to [the Maine State Forestry Service](https://www.maine.gov/dacf/mfs/forest_health/invasive_threats/browntail_moth_info.htm#where) BTMs feed on the foliage of hardwood trees and shrubs (oak, shadbush, apple, cherry, beach plum, rugosa rose, etc.). BTMs therefore primarily decimate deciduous trees. (There have been documented instances of BTMs feeding on conifers, but it is not as common so we will ignore this as a factor for the time being.) We reclassify the categories in the Landcover2004 layer as follows: 

 | Land Type      | Value |
| ----------- | ----------- |
| 2 Developed, High Intensity      | 0     |
| 3 Developed, Medium Intensity   | 0        |
| 4 Developed, Low Intensity   | 0        |
| 5 Developed, Open Space   | 0        |
| 6 Cultivated Crops   | 1        |
| 7 Pasture/Hay   | 0        |
| 8 Grassland/Herbaceous   | 0        |
| 9 Deciduous Forest   | 3        |
| 10 Evergreen Forest   | 0        |
| 11 Mixed Forest   | 2        |
| 12 Shrub/Scrub   | 2        |
| 13 Wetland Forest   | 1        |
| 15 Wetlands   | 0        |
| 16 Roads/Runway   | 0        |
| 19 Unconsolidated Shore   | 0        |
| 20 Bare Ground   | 0        |
| 21 Open Water   | 0        |
| 22 Blueberry Field   | 0        |
| 23 Recent Clearcut   | 0        |
| 25 Heavy Partial Cut   | 0        |
| 26 Regenerating Forest   | 2        |
| 27 Alpine   | 0        |

# Roads
The `roads` layer contains the line vector shapefile for all of the roads in Waterville. Here is what it looks like:

<img src="https://github.com/carriemn00/browntailmoth/blob/main/figs/roads.png" width = "400">

## Euclidean Distance
We calculate the distance between each point in the city and its nearest road using the [Euclidean Distance Tool](https://sites.google.com/colby.edu/mgimond-arcgis-pro/map-algebra-global-operations) in the Spatial Analysis extension. The resulting raster `dist2roads` is our output. 

We also rescore the dist2roads layer according to what distances are **most susceptible to BTM infestation.** We reclassify the distance categories in dist2roads as follows:

(_Here I used Natural Breaks (Jenks)_:) 
| Distance to Road (m)     | Value |
| ----------- | ----------- |
| 0-92.205748 | 3     |
| 92.205748-223.401355 | 2     |
| 223.401355-407.812851| 1     |
| 407.812851-1078.807251| 0     |

# Waterville Urban Parcels
The `Waterville_parcels` shapefile contains polygons representing all the different urban land areas in Waterville, colored by land type. The Waterville urban parcel layer looks like this:

<img src="https://github.com/carriemn00/browntailmoth/blob/main/figs/waterville_parcels.png" width = "400">

## Add light pollution values to Parcel Data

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


Using Feature to Raster, we convert our light pollution scores into a raster of pixels that is colored by those scores. 
<img src="https://github.com/carriemn00/browntailmoth/blob/main/figs/Parcel Light Pollution.png" width = "400">

# Browntail Affected Trees Datasets
## MSFS 2021

(_Here I used Natural Breaks (Jenks)_:) 
| Distance to MSFS BTM tree (m)     | Value |
| ----------- | ----------- |
| 0-592.096202| 3     |
| 592.096202-1188.495428| 2     |
| 1188.495428-1977.670162| 1     |
| 1977.670162-3524.177246| 0     |

## Citizen 2021

(_Here I used Natural Breaks (Jenks)_:) 
| Distance to Citizen'21 BTM Tree(m)     | Value |
| ----------- | ----------- |
| 0-288.372653| 3     |
| 288.372653-620.683743| 2     |
| 620.683743-1022.955063| 1     |
| 1022.955063-1746.872803| 0     |

## Bartlett 2021

(_Here I used Natural Breaks (Jenks)_:) 
| Distance to Bartlett'21 BTM Tree (m)     | Value |
| ----------- | ----------- |
| 0-0.000282| 3    |
| 0.000282-0.000976| 2     |
| 0.000976-0.002016| 1     |
| 0.002016-0.003314| 0     |

# Raster Calculator
` "%dist2roads_reclass_model%" + "%parcel_lightpol_model%" + "%bartlett_2021_reclassdens_model%"  + "%msfs_2021_reclassdist%" + "%citizen_2021_reclassdist_model%" +  "%Reclass_landcover%"`
<img src="https://github.com/carriemn00/browntailmoth/blob/main/figs/index_2021.png" width="500" height="500">

Values range from 5 (low) to 18 (high). 