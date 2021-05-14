### ## Welcome to the EPSCoR geoServer Class/Constructor section of the wiki

Goals for this documentation
* Show how everything starts and connects
* Show what imports are required to have the program run.

     *  def __init__(self, max = 0, data_source = 'cema', data_format = 'application/json', ): # parameterized __init__ to pass
   ### params
     * Data source is where the data will be coming from
     * Data format is only application or json

### Notes

* The class constructor should be the first thing that is run
* Running the code block for class/constructor will allow for other programs to be run to work with the data
* Make sure that you can run the different imports
* The different imports include time, geopandas, urllib, datetime, pandas
* The imports are put at the start of every program
* If you use Jupyter Notebook and these imports do not run, you'll need to pip install these imports into your computer
* To pip install, just have a block where you can put code in and then enter !pip install _____ (whatever you want to install, you fill in that blank)

***

* self.server_url is the URL where the data is going to be taken from       # useful params on creation
* self.workspace will cite the server_url
* self.service gives out the service used in the program
* self.version is the version of the program that will be used
* self.request is used to request a certain feature of the dataset
* self.feature_name will give you the name of the data source used in the function
* self.format = 'outputFormat={}'.format(data_format)
* self.query_start will give a link of the dataset
* self.maxFeatures will bring out the data in a small or big set

```
import time
import geopandas as gpd
import urllib
import datetime as dt
import pandas as pd

class wicced():
    #constructor
    def __init__(self, max = 0, data_source = 'cema', data_format = 'application/json', ): # parameterized __init__ to pass
        self.server_url = 'https://udel-geoserver.nautilus.optiputer.net/geoserver/'       # useful params on creation
        self.workspace = 'cite'
        self.service = 'ows?service=WFS'
        self.version = 'version=1.0.0'
        self.request = 'request=GetFeature'
        self.feature_name = 'typeName=' + self.workspace + ':' + data_source
        self.format = 'outputFormat={}'.format(data_format)
        self.query_start = 'CQL_FILTER='
       self.maxFeatures = 'maxFeatures={}'.format(max)
*         print(self.maxFeatures)
```