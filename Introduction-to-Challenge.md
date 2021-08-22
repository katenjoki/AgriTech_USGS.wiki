Welcome to the AgriTech_USGS wiki!

# AgriTech USGS-LIDAR Challenge

## Table of Contents
* [Business Objective](1)
* [Challenge](1)
* [GEOSOME (Python package)](geosome Package)
* [Project dependencies](2)

<h2> Business Objective </h2>
AgriTech, is very interested in how water flows through a maize farm field. This knowledge will help them improve their research on new agricultural products being tested on farms.

AgriTech would like to be able to better understand which parts of the farm are likely to produce more or less maize.

**Why?**
So that if they try a new fertilizer on part of this farm, they have more confidence that any differences in the maize harvest are due mostly to the new fertilizer changes, and not just random effects due to other environmental factors.  

* Water is very important for crop growth and health, hence AfriTech believe that they can better predict maize harvest if they understand how water flows through a field, and which parts are likely to be flooded or too dry. 
* One important ingredient to understanding water flow in a field is by measuring the elevation of the field at many points.

* The USGS recently released high resolution elevation data as a lidar point cloud called **USGS 3DEP** in a [public dataset on Amazon.](https://registry.opendata.aws/usgs-lidar/) This dataset is essential to build models of water flow and predict plant health and maize harvest. 
* The 3DEP point cloud data was compressed using the LASzip compression encoding in the us-west-2 region. The data was then organised as Entwine Point Tile (EPT) resources

<h2> Challenge </h2>
The task is to write a modular python code/package that:

* connects to the API
* queries the data model to select with  a specified input, i.e. a boundary (GPS coordinates polygon) as input 
* get a desired output, i.e. a raster of the height of the terrain within the boundary