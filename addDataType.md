### Welcome to the EPSCOR geoserver data type section of the wiki

Goals for this documentation
* How to add a data type

     * addDataType
         * set the data type for retrieval
         ### params:
          * type - a string containing the data type to be retrieve

* With this function here, when you have a large file being read by geopandas or pandas
There will be a lot of different data types and with this function, you can pull out a
single one and have only that data type read in the file.


data type: be able to get specific
type of data out of a list.
Values taken are strings

```
def addDataType(self, type):
```

When a user wants to pull up the data using geopandas
They can use the following

```
gpd.read_file(my_api.buildUrl())
```

And the informatation will be read out in a dataframe.

The user can use addDataType and pull up one particular data type.
```
my_api = wicced(data_source = 'cema', max = 10)
my_api.addDataType('Wind Direction')
```
```
gpd.read_file(my_api.buildUrl())
```

![addDataType](https://user-images.githubusercontent.com/58920927/120833981-6cd60700-c530-11eb-9cf9-1499d3d1ad28.PNG)
