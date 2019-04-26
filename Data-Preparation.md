The following diagram outlines the data preparation pipeline

<p align="center">
  <img src="images/SI_699_process_map.png" width="800" height="500"/>
</p>

# Steps 

## SFMTA 
1. Run the `get_sfmta_data.ipynb` notebook to download, cleanup, and format the SFMTA data. The steps are the following: 
    1. Downloads the data from SFMTA website. There should be one file for one day. 
    2. The raw data contains errors which include:
        - 2nd row getting read as being part of the header
        - Extra newline between each line 
    3. Clean up formatting errors in the data 
    4. Each speed record has a longitude and latitude coordinate. Map these readings to corresponding census boundaries. 
    5. Once each record is mapped to a census boundary, sort these out into separate census boundary files. 
    6. Remove any outliers
        - Inactive vehicle types
        - Abnormally fast speed records (30ms = 67mph)
    7. Generate weights for calculating performance scores later
        - Some regions are much more 'active' than others. 
        - When calculating an averaged RMSE or MAE score, we will use the number of records in each region file as weights to calculate a weighted average score. Having more records is interpreted as being more active. Having accurate predictions in active regions has more important than less active regions. 
    8. Format data into hour frequency time series table, where each row is a census boundary and the columns are 'H' time steps spanning a certain range. 

## Twitter
1. Run the `aggregate_census_zones.ipynb` notebook to dissolve all census boundaries to produce one giant GIS Polygon. This will be used as the 1st step of the filtration step of tweets. 
2. Run the `tweet_filtering.ipynb` notebook to filter out relevant tweets based on set criteria. 
3. Load the aggregated SF census boundary shp file `aggregate_census_zones.shp`.
4. For each tweet file, read one tweet at a time
5. Check if geolocation information is available in the following order of priority:
    1. `coordinates` is present is tweets are assigned an exact location. 
    2. `geo` is an outdated field. If present, extract the exact coordinates.
    3. `place` is always present if the Tweet is geotagged. Place is a Polygon, so we will get the centroid of the shape as its coordinates. 
6. Save filtered tweets by day as csv file. 
7. Run the `tweet_mapper.ipynb` notebook to map, aggregate, and format tweet data to a time series table. 
    1. Match the timezone of tweets from Coordinated Universal Time to Pacific Standard Time
    2. Map each Tweets coordinates to its corresponding census boundary. 
    3. Once each Tweet is mapped to a census boundary, sort these out into separate census boundary files. 
    4. Format data into hour frequency time series table, where each row is a census boundary and the columns are 'H' time steps spanning a certain range. 
