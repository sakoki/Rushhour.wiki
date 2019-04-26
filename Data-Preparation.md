The following diagram outlines the data preparation pipeline

<p align="center">
  <img src="images/SI_699_process_map.png" width="800" height="500"/>
</p>

# Steps 
## SFMTA 
1. Run the `get_sfmta_data.ipynb` notebook to download, cleanup, and format the SFMTA data. 
2. 

## Twitter
1. Run the `aggregate_census_zones.ipynb` notebook to dissolve all census boundaries to produce one giant GIS Polygon. This will be used as the 1st step of the filtration step of tweets. 