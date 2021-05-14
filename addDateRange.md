### Welcome to the EPSCoR geoServer addDateRange section of the wiki

Goals for this documentation
* Be able to find data between a start date and an end date

  addDateRange
    * sets a specific date range for retrieval
    ### params:
     * start - a string of the format YYYY-mm-dd HH:MM for the starting time
     * end - a string of the format YYYY-mm-dd HH:MM for the ending time
     * Date range : find the dates in any range
     * Provides time for buildURL
     * Values taken are strings
```
    def addDateRange(self, start, end):
        self.start = dt.datetime.strptime(start, '%Y-%m-%d %H:%M')
        self.end = dt.datetime.strptime(end, '%Y-%m-%d %H:%M')
```