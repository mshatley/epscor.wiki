### Welcome to the EPSCoR geoServer addDateRange section of the wiki

Goals for this documentation
* Be able to find data between a start date and an end date

  addDateRange
    * sets a specific date range for retrieval
    ### params:
     * start - a string of the format YYYY-mm-dd HH:MM for the starting time
     * end - a string of the format YYYY-mm-dd HH:MM for the ending time
     * Date range : find the dates in any range
     * Provides time for buildURL
     * Values taken are strings
```
    def addDateRange(self, start, end):
        self.start = dt.datetime.strptime(start, '%Y-%m-%d %H:%M')
        self.end = dt.datetime.strptime(end, '%Y-%m-%d %H:%M')
```

To make addDateRange work, add whatever date range that is prefererred
Then to be able to access the url where the range is stored and to be
able to pull up the data in table, the following works

```
api.addDateRange('2011-02-01 00:00', '2011-07-15 00:00')
url = api.buildUrl()
df = gpd.read_file(url)
```

For api.buildUrl(), call url or the variable used in a new cell block to pull it up
to read the data in a table using geopandas, call df or whatever variable used in a new cell block