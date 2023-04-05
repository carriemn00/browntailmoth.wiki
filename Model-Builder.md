Initial model is complete! (with deciduous canopy :)

Here is what we need to do:
- Arbitrary scoring systems: keep it simple (not a lot of breaks in reclassify); this is arbitrary look for literature that relates to this if possible. We need to score the following rasters:
- Landcover (what tree types are most susceptible)
- Dist2roads (how close to roads do BTMS live)
- parcel_lightpol (What urban parcels do BTMS tend to live near)
- msfs_2021 (categorize distance to affected trees)
- citizen_2021 (categorize distance to affected trees)
- bartlett_2021 (categorize point density of affected trees)
- bartlett_2022 (don't currently include in the 2021 index)

For the raster calculator itself - play around with weighting the impact of particular parcels (Landcover might have 2x as impact as roads for instance). 

Overall, present multiple different scoring schemes and work with arbitrary scoring systems.

We want to reclassify our scores to reflect conditions that are most susceptible to BTM infestation. Then our index will do a better job. 

**If model is not running, look into removing `waterville_boundary` as a mask. (doesn't work for some reason???)**

Discuss scoring and presentation prep with Thom