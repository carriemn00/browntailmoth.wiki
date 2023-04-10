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

We will rescore the Landcover2004 layer according to what tree types are **most susceptible to BTM infestation.** According to [the Maine State Forestry Service](https://www.maine.gov/dacf/mfs/forest_health/invasive_threats/browntail_moth_info.htm#where) BTMs feed on the foliage of hardwood trees and shrubs (oak, shadbush, apple, cherry, beach plum, rugosa rose, etc.). We reclassify the categories in the Landcover2004 layer as follows: 

 

# Roads

# Waterville Urban Parcels

# Browntail Affected Trees Datasets
## MSFS 2021
## Citizen 2021
## Bartlett 2021

# Raster Calculator
