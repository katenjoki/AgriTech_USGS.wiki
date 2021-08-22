## geosome python package

geosome is a modular python code/package that was created so as to connect to the AWS API, query the data model to select with  a specified input and get a desired output. 

<h2> Overview of data source and formats </h2>

* The USGS recently released high resolution elevation data as a lidar point cloud called USGS 3DEP in a [public dataset on Amazon](https://registry.opendata.aws/usgs-lidar/). This dataset is essential to build models of water flow and predict plant health and maize harvest.

* The 3DEP point cloud data was compressed using the LASzip compression encoding in the us-west-2 region. The data was then organised as [Entwine Point Tile (EPT)](https://entwine.io/entwine-point-tile.html) resources

<h2> Project dependencies </h2>

<h3>Point Data Abstraction Library (PDAL)</h3>

* [PDAL](https://pdal.io/) is an open source software for translating, extracting, filtering, and exploiting geospatial point cloud data stored as Entwine Point Tile (EPT).json file. PDAL was used to build a pipeline over specific bounds and region which will be used to load and fetch the usgs data

<h3> PDAL </h3>
* Point Data Abstraction Library (PDAL) is open source software for translating, extracting, filtering, and exploiting geospatial point cloud data.
* PDAL will be used to build a pipeline over specific bounds and region which will be used to load and fetch 

