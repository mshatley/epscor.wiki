### Welcome to the getting started section of the EPSCoR geoServer wiki

Goals for this documentation
* Make it easier for user to understand how everything works.
* Show how to put together the code to print out specific outputs.


***

```
my_api = wicced(data_source = 'cema', max = 100)
print(my_api)
```

Sets a variable which is my_api equal to the name of the class/constructor
which is wicced and grab the datasource
Max is how much data you want in a data frame/table of data.

***
Next up is trying to add a date/pull up a particular date. These different date formats are
formats that are accepted and can print


***

```
my_api.addDate('2012-6-6 12:30')
```

```
my_api.date
```
The output will come out as Timestamp('2012-06-06 12:30:00')

If you decide instead of that date, you wanted to add

```
my_api.addDate('1970 January 1, 3:34 am ')
```

Then the output will be Timestamp('1970-01-01 03:34:00')

![apiDate](https://user-images.githubusercontent.com/58920927/120897943-b5f08e80-c5f6-11eb-951d-68d406ecf5fc.PNG)


***
Next up is the server_url. If the user wants to get a url that is linked to the code/data, input into a new code block

```
my_api.server_url
```
The output will be 'https://udel-geoserver.nautilus.optiputer.net/geoserver/'

![apiServerUrl](https://user-images.githubusercontent.com/58920927/120897956-c6a10480-c5f6-11eb-893a-63a81540689b.PNG)


There is also options to print out the feature name put into the original wicced class code block with 

```
my_api.feature_name
```

The output will come out as 'typeName=cite:cema'

![apiFeatureName](https://user-images.githubusercontent.com/58920927/120897968-d6204d80-c5f6-11eb-837d-d067359f4ba7.PNG)


You could also build a URL that will lead you into a block of data on a different tab when you enter

```
my_api.buildUrl()
```

The output will be 'https://udel-geoserver.nautilus.optiputer.net/geoserver//cite/ows?service=WFS&version=1.0.0&request=GetFeature&typeName=cite:cema&maxFeatures=10&outputFormat=application/json&CQL_FILTER=dtg=%272012-06-06T12%3A30%3A00Z%27'

![apiBuildURL](https://user-images.githubusercontent.com/58920927/120897978-e0424c00-c5f6-11eb-9c42-ae3b0faf5a5c.PNG)


***

Finally, to pull out the data from the URL onto an output, add on a new code block

```
gpd.read_file(my_api.buildUrl())
```

This will use geopandas to read the file and depending on what number you had for max when you first made my_api
will put that many onto the data frame whether it is 5 or 10 or 100.

addDataType can be used to view information on a particular data type

![addDataType](https://user-images.githubusercontent.com/58920927/121019944-e3137d00-c76d-11eb-8978-430618db9208.PNG)

Versions of the data can be viewed in either csv or json format

![csv json](https://user-images.githubusercontent.com/58920927/121020195-240b9180-c76e-11eb-8cdd-42fbce966ca3.PNG)

![data](https://user-images.githubusercontent.com/58920927/121020279-371e6180-c76e-11eb-97ac-14b8e30a8d8f.PNG)

![cema_json](https://user-images.githubusercontent.com/58920927/121020388-561cf380-c76e-11eb-9727-e919065c292a.PNG)

![cemacsv](https://user-images.githubusercontent.com/58920927/121020449-5f0dc500-c76e-11eb-8a5c-af4ce5854003.PNG)

Someone can also view the data of a data source on a certain month by using the get_full_query_by_month

![image](https://user-images.githubusercontent.com/58920927/121020752-ab590500-c76e-11eb-8836-289692a4310e.png)

Finally, with this in place, the seperate_by_location can be used to get an even more prepared_dataset
which can be used for machine learning later on.

![image](https://user-images.githubusercontent.com/58920927/121021087-01c64380-c76f-11eb-9cfb-b86731900a47.png)

