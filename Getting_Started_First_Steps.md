### Welcome to the getting started section of the EPSCoR geoServer wiki

Goals for this documentation
* Make it easier for user to understand how everything works.
* Show how to put together the code to print out specific outputs.


***

Be sure that right packages are installed (pandas and geopandas)

To install geopandas the user must run

```
!pip install geopandas
```

To install pandas the user must run

```
!pip install pandas
```

Once the packages are installed, run in a new cell block

```
import time
import geopandas as gpd
import urllib
import datetime as dt
import pandas as pd
```

![imports](https://user-images.githubusercontent.com/58920927/121525609-8b238300-c9c6-11eb-8c93-f966b6f6014c.PNG)


These different imports are needed for the code to run properly

```
my_api = wicced(data_source = 'cema', max = 100)
```

![my_api](https://user-images.githubusercontent.com/58920927/121525739-b5754080-c9c6-11eb-8edd-f988c70a8e5c.PNG)


Sets a variable which is my_api equal to the name of the class/constructor
which is wicced and grab the datasource
Max is how much data you want in a data frame/table of data.

***
Next up is trying to add a date/pull up a particular date. These different date formats are
formats that are accepted and can print


***

```
my_api.addDate('11:30 am 2-15-2021')
```

```
my_api.date
```
The output will come out as Timestamp('2021-02-15 11:30:00')

![date](https://user-images.githubusercontent.com/58920927/121517548-827a7f00-c9bd-11eb-9654-7ea02753bbbb.PNG)



If you decide instead of that date, you wanted to add

```
my_api.addDate('1970 January 1, 3:34 am ')
```

Then the output will be Timestamp('1970-01-01 03:34:00')

![date](https://user-images.githubusercontent.com/58920927/121517822-c79eb100-c9bd-11eb-98b8-8e3846662ea2.PNG)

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
my_api = wicced(data_source = 'cema', max = 10)
my_api.addDataType('Wind Direction')
gpd.read_file(my_api.buildUrl())
```

This will use geopandas to read the file and depending on what number you had for max when you first made my_api
will put that many onto the data frame whether it is 5 or 10 or 100.

addDataType can be used to view information on a particular data type

![readfile](https://user-images.githubusercontent.com/58920927/121518323-5ad7e680-c9be-11eb-942a-050f7857fcac.PNG)

Versions of the data can be viewed in either csv or json format

```
prepared_dataset.to_csv('cema_data.csv')
```
```
prepared_dataset.to_csv('cema_data.json')
```

![csv json](https://user-images.githubusercontent.com/58920927/121020195-240b9180-c76e-11eb-8cdd-42fbce966ca3.PNG)

![data](https://user-images.githubusercontent.com/58920927/121020279-371e6180-c76e-11eb-97ac-14b8e30a8d8f.PNG)

![cema_json](https://user-images.githubusercontent.com/58920927/121020388-561cf380-c76e-11eb-9727-e919065c292a.PNG)

![cemacsv](https://user-images.githubusercontent.com/58920927/121020449-5f0dc500-c76e-11eb-8a5c-af4ce5854003.PNG)

Someone can also view the data of a data source on a certain month by using the get_full_query_by_month
```
red_clay_upper_left = (39.868145, -75.701470)
red_clay_lower_right = (39.706995, -75.607677)

new_dataset = get_full_query_by_month('cema', pd.Timestamp('01-01-2011'), pd.Timestamp('12-31-2011'), red_clay_upper_left, red_clay_lower_right, feature=False)
```

![image](https://user-images.githubusercontent.com/58920927/121020752-ab590500-c76e-11eb-8836-289692a4310e.png)

Finally, with this in place, the seperate_by_location can be used to get an even more prepared_dataset
which can be used for machine learning later on.
```
prepared_dataset = seperate_by_location(new_dataset, 'prep')
```
```
prepared_dataset
```

![image](https://user-images.githubusercontent.com/58920927/121021087-01c64380-c76f-11eb-9cfb-b86731900a47.png)

