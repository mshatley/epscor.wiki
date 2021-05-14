### Welcome to the EPSCoR geoServer get_full_query_by_month section of the wiki

Goals for this documentation
* Requests data from the stated data source each month in the interval of time
* Collecting the unique collection of all samples in that time interval.


     * def get_full_query_by_month(data_source, start, end, ul, lr, feature=False): # This is the prefered way to pull data
         * Anything in the data source within
         * that time will be shown
       ### params:
       * data_source : one of <cema, usgs or ncep>
       * start, end  : pandas Timestamp objects
       * ul, lr      : tuples of gps coordinates
       * feature     : any sing data type present in <data_source>, or false to get all data types

```
def get_full_query_by_month(data_source, start, end, ul, lr, feature=False):

    max_rows = 1000000
    so_far = []
    for year in range(start.year, end.year + 1):
        for month in range(1, 13):
            first_day = pd.Timestamp(year=year, month=month, day=1)
            last_day  = pd.Timestamp(year=year, month=month, day=first_day.daysinmonth)
            
            api = wicced(max=max_rows, data_source=data_source)
            api.addDateRange(first_day.strftime('%Y-%m-%d %H:%M'), 
                             last_day.strftime('%Y-%m-%d %H:%M'))
            api.addBox(ul[1], 
                       ul[0], 
                       lr[1], 
                       lr[0])
            if feature:
                api.addDataType(feature)
            url = api.buildUrl()
            print("Requesting year {} month {}".format(year, month))
            t0 = time.time()
            tmp = gpd.read_file(url)
            print("Request took {:.1f} seconds".format(time.time() - t0))
            so_far += [tmp]
            print("Got {} rows".format(tmp.shape))
#             if tmp.shape[0] == max_rows:
#                 tmp = tmp.sort_values(by='dtg')
#                 start = pd.to_datetime(tmp.dtg.unique()[-1]).strftime('%Y-%m-%d %H:%M')
#                 print(start)
#             else:
    full_dataset = pd.concat(so_far, axis=0)
    return full_dataset
```