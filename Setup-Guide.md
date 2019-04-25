# 1. System configuration 
1. Set up virtualenv to create an isolated Python environment by typing the following in the terminal: 
```bash
pip3 install virtualenv
virtualenv -p python3.6 <envname>
cd <envname>
source bin/activate 
```
2. Clone the Rushhour repository 
3. Create an environment with python version 3.6 (Not 3.7 - geopandas will break otherwise) 
4. Install relevant packages using the following:
```bash
pip install -r requirements.txt
```

# 2. Getting the data

For this project, the following datasets were used: 

| Files                                                                                                                              | Provider                                              | Description                                                                                                                                                                                                                                          | Structure |
| :--------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :-------- |
| Tweets                                                                                                                             | University of Michigan                                | UoM has access to 10% of all tweets daily (~500 million estimated daily --> 50,000,000).                                                                                                                                                             | json      |
| [SFMTA Vehicle Speeds](https://data.sfgov.org/Transportation/Historical-raw-AVL-GPS-data/5fk7-ivit)                                | San Francisco Municipal Transportation Agency (SFMTA) | Historical raw AVL/GPS recordings of SFMTA operated vehicle speed and geolocation (lon, lat) over 24hrs from 2013 - 2016.                                                                                                                            | csv       |
| [SF Census blocks 2010](https://data.sfgov.org/Geographic-Locations-and-Boundaries/Census-2010-Tracts-for-San-Francisco/rarb-5ahf) | Census Bureau                                         | Statistical areas bounded by visible features such as roads, streams, railroad tracks, and by nonvisible boundaries such as property lines, city township, school district, county limits, and short line-of-sight extensions of roads.<sup>1</sup> | shp       |

The Twitter data was provided by the University of Michigan. Any other source of Twitter data should work as long they match the timeframe of the available speed data. 

A filtered and formatted version of the Census boundary file is available in the `temp_data` directory as `sf_GEOID_GIS_data.shp`. However, if you wish to download the raw copy, simply click on the link to be directed to the source website. 

To download the SFMTA speed data, we must make an FTP request. Please run the following notebook `get_sfmta_data.ipynb` under the `playground/` directory. 

After you have completed steps 2 and 3, you are now ready to run the code to train a neural network and make speed predictions. Please refer to the [[documentation|Technial Documentation]] to get a more detailed overview of data preparation and model construction. 

---
1.  Rossiter, K. (2011). What are census blocks?. [online] The United States Census Bureau. Available at: <https://www.census.gov/newsroom/blogs/random-samplings/2011/07/what-are-census-blocks.html> [Accessed 25 Apr. 2019].