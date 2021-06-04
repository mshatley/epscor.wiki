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

It will pull up a table full of data and
there will be a lot of data types.
To see how many data types there are in the dataset
and that is with

```
df = gpd.read_file(my_api.buildUrl())
df['type'].unique()
```

There is a method to look at a particular
data type and when the user has that type name,
it can be written as 

```
my_api.addDataType('the_data_type')
```

And the informtion of that particular data type will show.

![addDataType](https://user-images.githubusercontent.com/58920927/120833981-6cd60700-c530-11eb-9cf9-1499d3d1ad28.PNG)
