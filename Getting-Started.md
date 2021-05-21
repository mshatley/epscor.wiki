Welcome to the Getting Started section of the EPSCoR geoServer section of the wiki

Have a Python code compiler open (jupyter notebook, jupyter lab)

Ensure that you have the correct imports so that you can run the program.

The imports include time, pandas, geopandas, urllib, datetime

```
import time
import geopandas as gpd
import pandas as pd
import urllib
import datetime as dt
```

If some of these aren't running on your computer, run on a new cell block and fill in 
whatever of the above 5 you want to install by using

```
!pip install 
```

After, you want to have the class/constructor in the beginning

```
import time
import geopandas as gpd
import pandas as pd
import urllib
import datetime as dt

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
```

Next, you want the documentation for addDate, addDateRange, addDataType, addBox, changeFormat, buildUrl, etc... to put everything together