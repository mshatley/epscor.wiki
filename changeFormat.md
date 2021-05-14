Welcome to the EPSCoR geoServer changeFormat section of the wiki

Goals for this documentation
* select a different format for the returned data 

 * changeFormat
    ### params:
      * format - a string containing the desired format
      * valid options: csv, application/json
      * changeFormat: Changes to the kind of file requested
      * csv or application/json
```
    def changeFormat(self, format):
        self.format = "outputFormat=" + format
```