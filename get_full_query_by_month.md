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


