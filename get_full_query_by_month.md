### Welcome to the EPSCoR geoServer get_full_query_by_month section of the wiki

Goals for this documentation
* Requests data from the stated data source each month in the interval of time
* Collecting the unique collection of all samples in that time interval.


     * def get_full_query_by_month(data_source, start, end, ul, lr, feature=False): # This is the prefered way to pull data
         * Anything in the data source within
         
       ### params:
       * data_source : one of <cema, usgs or ncep>
       * start, end  : pandas Timestamp objects
       * ul, lr      : tuples of gps coordinates
       * feature     : any string data type present in data source, or false to get all data types

```
red_clay_upper_left = (39.868145, -75.701470)
red_clay_lower_right = (39.706995, -75.607677)

new_dataset = get_full_query_by_month('cema', pd.Timestamp('01-01-2011'), pd.Timestamp('12-31-2011'), red_clay_upper_left, red_clay_lower_right, feature=False)
```

![output](https://user-images.githubusercontent.com/58920927/121790295-ebbfe500-cbab-11eb-8748-6de9c12c54c1.PNG)
