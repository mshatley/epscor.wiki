### Welcome to the EPSCoR geoServer addDateRange section of the wiki

Goals for this documentation
* Be able to find data between a start date and an end date

  addDateRange
    * sets a specific date range for retrieval
    ### params:
     * start - a string that can take arbitrary format
     * end - a string that can take arbitrary format
     * Date range : find the dates in any range
     * Function only takes 2 params.

To make addDateRange work, add whatever date range that is prefererred
Then to be able to access the url where the range is stored and to be
able to pull up the data in table, the following works

```
api = wicced(max=1000000, data_source='ncep')
api.addDateRange('2011-02-01 00:00', '2011-04-01 00:00')

url = api.buildUrl()
df = gpd.read_file(url)
```

```
df
```

For api.buildUrl(), call url or the variable used in a new cell block to pull it up
to read the data in a table using geopandas, call df or whatever variable used in a new cell block.

![output](https://user-images.githubusercontent.com/58920927/121790274-c4691800-cbab-11eb-94c6-59674f1f436a.PNG)
