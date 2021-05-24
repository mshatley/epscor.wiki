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

```
 def addDate(self, date):
        ## date : string with format %Y-%m-%d %H:%M
        ## provides time for buildUrl
#         self.date = dt.datetime.strptime(date, '%Y-%m-%d %H:%M')
        
        self.date = pd.to_datetime(date, infer_datetime_format = True)
```

```
def addDateRange(self, start, end):
        ## date range : find the dates in any range
        ## provides time for buildURL
        ## Values taken are strings
        self.start = dt.datetime.strptime(start, '%Y-%m-%d %H:%M')
        self.end = dt.datetime.strptime(end, '%Y-%m-%d %H:%M')
```

```
 def addDataType(self, type):
        #data type: be able to get specific
        #type of data out of a list.
        ##Values taken are strings
        self.data_type = type
```

```
    def addBox(self, ul_lon, ul_lat, lr_lon, lr_lat):
        ##addBox: add coordinates to map out
        ##an area. ul_lon and ul_lat is upper
        ##left part of the box and lr_lon, lr_lat
        ##is lower right part of box.
        ##Value are numbers
        self.ul_lon = ul_lon
        self.ul_lat = ul_lat
        self.lr_lon = lr_lon
        self.lr_lat = lr_lat
```

With these in place, you can put into a new cell block

```
my_api = wicced(data_source = 'cema', max = 10)
print(my_api)
```

This will allow you to finally start picking data out of this source and you can add different formats including
the date formats you can find in the addDate documentation page.

There is a way to open up the data to be read

```
a_variable = gpd.read_file(my_api.buildUrl())
```
This can be called upon to finally pull up that data.

The user can find out the data types by writing
```
df = gpd.read_file(my_api.buildUrl())
df['type'].unique()
```

The user can call a particular data type to view/add
```
my_api.addDataType('a_data_type')
```
They can also use different date formats to pull up a particular date
using

* 3:34 am February 1, 1970
* February 1, 1970 3:34 am
* 2012-6-6 12:30
* 1970 January 1, 3:34 am
* 1970 1, January 3:34 am
* 11:30 am 2-15-2021

```
my_api.addDate('the_date_format')
```

The user can also use date range to get the information in between two dates
using
```
api.addDateRange('2011-02-01 00:00', '2011-07-15 00:00')
url = api.buildUrl()
df = gpd.read_file(url)
```

When the user calls df, they will a table read using geopandas that 
gets the informationbetween the two dates selected in date range and 
if they call url, a url will be an output that will send the user to 
another page where the data can be read.

The user can also test what format is being used by using

```
my_api.format
```
This will output the format which should either be application/json or csv
and the user can change the format by writing

```
my_api.changeFormat('application/json')
```
For application/json files or
```
my_api.changeFormat('csv')
```
for csv files