Welcome to the AgriTech_USGS wiki!

# Geosome python package

## What is Geosome?

> [Geosome](https://github.com/katenjoki/AgriTech_USGS/tree/master/geosome) is a modular python package that was created so as to connect to the LIDAR high definition elevation data - [USGS 3DEP](https://www.usgs.gov/core-science-systems/ngp/3dep). The goal is to output a raster of the height of the terrain within the boundary after accepting a boundary (GPS coordinates polygon) as input.

## How does it work?
1.  Connecting to the the AWS API
> Geosome extracts high resolution elevation data as a lidar point cloud called USGS 3DEP from a [public dataset on Amazon](https://registry.opendata.aws/usgs-lidar/). This dataset is essential to build models of water flow and predict plant health and maize harvest.

2.  Querying the data model
> The [geo_fetch](https://github.com/katenjoki/AgriTech_USGS/tree/master/geosome) function takes specific bounds and region as input and outputs the path of the generated .shp and .tif files.
  
> The [geo_shp](https://github.com/katenjoki/AgriTech_USGS/tree/master/geosome) function takes the geo_fetch .shp output path and generates an actual .shp file there.

> The [geo_elevation](https://github.com/katenjoki/AgriTech_USGS/tree/master/geosome) function inputs the .shp file and extracts elevation in metres and the geometry in a geopandas dataframe.

3.  Plotting the terrain visualization
>The [geo_plot_terrain](https://github.com/katenjoki/AgriTech_USGS/tree/master/geosome) function graphically displays the returned elevation files 

<h2> Project dependencies </h2>

* [PDAL](https://pdal.io/) is an open source software for translating, extracting, filtering, and exploiting geospatial point cloud data stored as Entwine Point Tile (EPT).json file. PDAL was used to build a pipeline over specific bounds and region which will be used to load and fetch the usgs data

* [Rasterio](https://rasterio.readthedocs.io/en/latest/) gives access to geospatial raster data. It reads and writes GoeTiff and other formats, and provides a Python API based on Numpy N-dimensional arrays and GeoJSON.

* [Shapely](https://shapely.readthedocs.io/en/stable/manual.html) enables easy extraction of geometries from geospatial data. 

* [GeoPandas](https://geopandas.org/) make working with geospatial data in python easier as it extends the datatypes used by pandas to allow spatial operations on geometric types. 