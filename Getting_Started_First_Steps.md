### Welcome to the getting started section of the EPSCoR geoServer wiki

Goals for this documentation
* Make it easier for user to understand how everything works.
* Show how to put together the code to print out specific outputs.


***

Very next code block

```
my_api = wicced(data_source = 'cema', max = 100)
print(my_api)
```

This block of code above will set a variable which is my_api equal to the name of the class/constructor
which is wicced and grab the datasource which is 'cema' (this can also be usgs or ncep depending on the
data source that is wanted.
Max is how much data you want in a data frame/table of data.

***
Next up is trying to add a date/pull up a particular date. These different date formats are
formats that are accepted and can print

```
my_api.addDate('3:34 am February 1, 1970')
my_api.addDate('February 1, 1970 3:34 am ')
my_api.addDate('2012-6-6 12:30')
my_api.addDate('1970 January 1, 3:34 am ')
my_api.addDate('1970 1, January 3:34 am ')
my_api.addDate('11:30 am 2-15-2021')
```

***
For example, if you use put in a new code block

```
my_api.addDate('2012-6-6 12:30')
```

That date will be stored and can be printed when it is called.

In a brand new code block, put in

```
my_api.date
```
The output will come out as Timestamp('2012-06-06 12:30:00')

If you decide instead of that date, you wanted to add

```
my_api.addDate('1970 January 1, 3:34 am ')
```

Then the output will be Timestamp('1970-01-01 03:34:00')

***
Next up is the server_url. If the user wants to get a url that is linked to the code/data, input into a new code block

```
my_api.server_url
```
The output will be 'https://udel-geoserver.nautilus.optiputer.net/geoserver/'

There is also options to print out the feature name put into the original wicced class code block with 

```
my_api.feature_name
```

The output will come out as 'typeName=cite:cema'

You could also build a URL that will lead you into a block of data on a different tab when you enter

```
my_api.buildUrl()
```

The output will be 'https://udel-geoserver.nautilus.optiputer.net/geoserver//cite/ows?service=WFS&version=1.0.0&request=GetFeature&typeName=cite:cema&maxFeatures=10&outputFormat=application/json&CQL_FILTER=dtg=%272012-06-06T12%3A30%3A00Z%27'

***

Finally, to pull out the data from the URL onto an output, add on a new code block

```
gpd.read_file(my_api.buildUrl())
```

This block of code will use geopandas to read the file and depending on what number you had for max when you first made my_api
will put that many onto the data frame whether it is 5 or 10 or 100.