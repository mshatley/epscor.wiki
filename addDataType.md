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

