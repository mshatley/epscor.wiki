### ## Welcome to the EPSCoR geoServer Class/Constructor section of the wiki

Goals for this documentation
* Show how everything starts and connects
* Show what imports are required to have the program run.

***
```
* import time
* import geopandas as gpd
* import urllib
* import datetime as dt
* import pandas as pd

class wicced():
    #constructor
    def __init__(self, max = 0, data_source = 'cema', data_format = 'application/json', ): # parameterized __init__ to pass
        ## Data source is where the data will be coming from
        ## Data format is only application or json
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