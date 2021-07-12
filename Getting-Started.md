# Intro

# List of Contents 

* <a href= '#addDate'>addDate</a>
* <a href= '#addDataType '>addDataType </a>
* <a href= '#addDateRange '>addDateRange </a>
* <a href= '#buildURL'>buildURL</a>
* <a href= '#GetFullQueryByMonth'>GetFullQueryByMonth</a>
* <a href= '#SeperateByLocation'>SeperateByLocation</a>

# <div id="Why">Why</div>

We have created a wiki to help support researchers accessing the system.  

Within the wiki you will find the following pages:

1. Getting Started (First Steps) - This will help you get all configurations set and ready to access the data.

2. Methods:
   * addDate - to help format requested dates into the proper format
   * addDataType - to get specific type of data out of a list
   * GetFullQueryByMonth - used to specify data grabs by month
   * addBox- specify a bounding box to return data only falling inside the box
   * addDateRange - specify a date range and return data inside that date range
   * changeFormat - specify data format for the data returned
   * buildURL- creates the fully parameterized url for call to geoserver
   * SeperateByLocation- returns data by location (and time)

3. Features/Information in Documentation:
   * Instantiate wicced.py
   * Define URL for data access
   * List features or data available
   * Specify data type of interest
   * Specify a date or date range
   * Define a bounding box
   * Export to CSV or JSON file types

Project Contributors
This code was developed for researchers working with Project WiCCED Data Core.

For questions, please contact tina.callahan@udel.edu
***

Goals for this documentation
* Make it easier for user to understand how everything works.
* Be able to make folders and clone repositories on GitHub
* Show how to put together the code to print out specific outputs.
* Help new comers have access to the program.

# Getting Started

In command prompt, or download GitBash put the clone feature in
make a directory by saying

```
mkdir WiccedTest
```

then go into the folder by putting in

```
cd WiccedTest
```
![gitcommands](https://user-images.githubusercontent.com/58920927/122798770-f4d94200-d28e-11eb-86db-f8584860169f.PNG)

then clone the github repo which will have all the files by typing in

```
git clone https://github.com/mshatley/epscor
```

and the folder you called WiccedTest will have all the files that are in this GitHub repo

![proof](https://user-images.githubusercontent.com/58920927/122798715-e559f900-d28e-11eb-906e-13f44cb9f16e.PNG)



***
Once the files have been cloned from the repo and the folder has been made
Use something to run your code like Google Collab, Jupyter Notebook, Jupyter lab, etc....
This page uses Anaconda Navigator which uses Jupyter Notebook, Jupyter Lab

![anacond_navigator](https://user-images.githubusercontent.com/58920927/122799531-d7f13e80-d28f-11eb-919c-cfcb6ef0029a.PNG)

To use the code from the files cloned from the github there will be packages
that will need to be installed and having the right environments in place
will solve that issue. Go to Environments and then Search and then write in
"pandas" and geopandas and pandas will show. Install both to have the environments
in place and will be able to use when it is time to run the code.

![Environments](https://user-images.githubusercontent.com/58920927/122799614-f0f9ef80-d28f-11eb-853d-712540f041e5.PNG)

Upload the wicced.py file onto Jupyter Notebook, Lab, etc...

Be sure that right packages are installed (pandas and geopandas)

***

# Installations

To install geopandas, run under the first block

```
!pip install geopandas
```

To install pandas the user must run

```
!pip install pandas
```

![pip install](https://user-images.githubusercontent.com/58920927/122799637-f9eac100-d28f-11eb-9b26-f2666bfb766d.PNG)

The machine used to run these commands already had them installed
Someone without the packages installed will get a note that it has
been installed.

Once the packages are installed, The user can use the wicced.py
constructor and functions in the first cell block of the wicced.py file.
the cell block can be run.

# Class/Constructor

There is a wicced class along with imports at the top of the page.

What this class wicced() does is put where it wants the
data from and in what format. The imports ensures that
the program can use certain features.

After the wicced.py code is run, something should be put in place
to test and hold everything to be used later and an example of
this would be the my_api code block written here.

***

```
my_api = wicced(data_source = 'cema', max = 100)
```

Sets a variable which is my_api equal to the name of the class/constructor
and sets a variable to find the data source and how much data should be in
a data frame/table of data.

# <div id="addDate">ddDate</div>

Trying to pull up/add a date in an arbitrary format can be done
because of the addDate function


* addDate(self, date):
     * params:
     * date : string with format %Y-%m-%d %H:%M
     * provides time for buildUrl

The addDate function can be used in different ways

```
my_api.addDate('11:30 am 2-15-2021')
```

```
my_api.date
```
The output will come out as Timestamp('2021-02-15 11:30:00')

![date](https://user-images.githubusercontent.com/58920927/121517548-827a7f00-c9bd-11eb-9654-7ea02753bbbb.PNG)



If instead of that date, another date written in a different
format can be done as well.


```
my_api.addDate('1970 January 1, 3:34 am ')
```

The output will be Timestamp('1970-01-01 03:34:00')

![date](https://user-images.githubusercontent.com/58920927/121517822-c79eb100-c9bd-11eb-98b8-8e3846662ea2.PNG)

***
# # <div id="addDateRange">addDateRange</div>

addDateRange is another function in the wicced.py that can be used.

* addDateRange
   * params:
   * start - a string that can take arbitrary format
   * end - a string that can take arbitrary format
   * Date range : find the dates in any range
   * Function only takes 2 params.

The addDateRange can be used to find the data in a data source in
a selected time range and be visualized in a data table.

#addDateRange

```
api = wicced(max=1000000, data_source='ncep')
api.addDateRange('2011-02-01 00:00', '2011-04-01 00:00')

url = api.buildUrl()
df = gpd.read_file(url)
```

```
df
```

![output](https://user-images.githubusercontent.com/58920927/121790274-c4691800-cbab-11eb-94c6-59674f1f436a.PNG)

***
# server_url

server_url can paste a link that can be used to view the data

```
my_api.server_url
```
Output will be 'https://udel-geoserver.nautilus.optiputer.net/geoserver/'

![apiServerUrl](https://user-images.githubusercontent.com/58920927/120897956-c6a10480-c5f6-11eb-893a-63a81540689b.PNG)

***

There is also options to print out the feature name put into the original wicced class code block with 

# feature_name

```
my_api.feature_name
```

The output will come out as 'typeName=cite:cema'

![apiFeatureName](https://user-images.githubusercontent.com/58920927/120897968-d6204d80-c5f6-11eb-837d-d067359f4ba7.PNG)

***

There is an option to build a URL that will can be used to view the data in another tab

# <div id="buildUrl">buildUrl</div>

```
my_api.buildUrl()
```

The output will be 'https://udel-geoserver.nautilus.optiputer.net/geoserver//cite/ows?service=WFS&version=1.0.0&request=GetFeature&typeName=cite:cema&maxFeatures=10&outputFormat=application/json&CQL_FILTER=dtg=%272012-06-06T12%3A30%3A00Z%27'

![apiBuildURL](https://user-images.githubusercontent.com/58920927/120897978-e0424c00-c5f6-11eb-9c42-ae3b0faf5a5c.PNG)


***

To pull out the data from the URL onto an output, the geopandas read file
ability is useful.

# <div id="addDataType">addDataType</div>


```
my_api = wicced(data_source = 'cema', max = 10)
my_api.addDataType('Wind Direction')
gpd.read_file(my_api.buildUrl())
```

This will use geopandas to read the file and depending on what number you had for max when you first made my_api
will put that many onto the data frame whether it is 5 or 10 or 100.

addDataType can be used to view information on a particular data type

* addDataType
   * set the data type for retrieval
   * params:
   * type - a string containing the data type to be retrieve

![output](https://user-images.githubusercontent.com/58920927/121788140-ddb49900-cb98-11eb-9cf9-8f709838e235.PNG)

***


Versions of the data can be viewed in either csv or json format

```
prepared_dataset.to_csv('cema_data.csv')
```
```
prepared_dataset.to_csv('cema_data.json')
```

![cema_json](https://user-images.githubusercontent.com/58920927/121020388-561cf380-c76e-11eb-9727-e919065c292a.PNG)

![cemacsv](https://user-images.githubusercontent.com/58920927/121020449-5f0dc500-c76e-11eb-8a5c-af4ce5854003.PNG)

***

There are ways to view the data of a data source on a certain month by using the get_full_query_by_month

# <div id="GetFullQueryByMonth">GetFullQueryByMonth</div>


* GetFullQueryByMonth(data_source, start, end, ul, lr, feature=False)
    * params:
    * data_source : one of <cema, usgs or ncep>
    * start, end  : pandas Timestamp objects
    * ul, lr      : tuples of gps coordinates
    * feature     : any sing data type present in <data_source>, or false to get all data types
```
red_clay_upper_left = (39.868145, -75.701470)
red_clay_lower_right = (39.706995, -75.607677)

new_dataset = GetFullQueryByMonth('cema', pd.Timestamp('01-01-2011'), pd.Timestamp('12-31-2011'), red_clay_upper_left, red_clay_lower_right, feature=False)
```

![output](https://user-images.githubusercontent.com/58920927/121788157-12c0eb80-cb99-11eb-9119-1d9ac3a53fc0.PNG)

***
# SeparateByLocation

The SeparateByLocation can be used to get an even more prepared_dataset
which can be used for machine learning later on.

* # <div id="SeperateByLocation">SeperateByLocation</div>

   * params: 
   * dataset    : output of get_full_query_by_month for a single feature
   * prefix     : string to idenify the feature

```
prepared_dataset = SeparateByLocation(new_dataset, 'prep')
```
```
prepared_dataset
```

![output](https://user-images.githubusercontent.com/58920927/121788400-03db3880-cb9b-11eb-9026-970dcc7dee19.PNG)

