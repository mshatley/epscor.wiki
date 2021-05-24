### Welcome to the EPSCoR geoServer buildURL section of the wiki

Goals for this documentation
* Put together url strings together to make a fully functional one.

    * buildUrl
      * pulls the input user selections together to create a URL for retreiving data
    ### Params: None
     * Return Value: a string containing the encoded URL
     * constructs query url with parameters as given from above functions.
     * makes a link you can go to

```
    def buildUrl(self):

        full_url = '/'.join([self.server_url, self.workspace, self.service])
        full_url += '&' + '&'.join([self.version, self.request, self.feature_name, self.maxFeatures, self.format])
        query_string = ''
        if hasattr(self, 'date'):
            query_string += "dtg='" + self.date.strftime('%Y-%m-%dT%H:%M:00Z') + "'"
        elif hasattr(self, 'start') and hasattr(self, 'end'):
            query_string += "dtg between '" + self.start.strftime('%Y-%m-%dT%H:%M:00Z') + "' and '" + self.end.strftime('%Y-%m-%dT%H:%M:00Z') + "'"
        if hasattr(self, 'data_type'):
            if not query_string:
                query_string = "type='" + self.data_type + "'"
            else:
                query_string = query_string + " and type='" + self.data_type + "'"
        if hasattr(self, 'ul_lon') and hasattr(self, 'ul_lat') and hasattr(self, 'lr_lat') and hasattr(self, 'lr_lon'):
#             print('ADDING BOUNDING BOX')
            if not query_string:
                query_string = "bbox(geom," + ",".join([str(self.ul_lon),str(self.ul_lat),str(self.lr_lon),str(self.lr_lat)])+")"
            else:
                query_string = query_string + " and bbox(geom," + ",".join([str(self.ul_lon),str(self.ul_lat),str(self.lr_lon),str(self.lr_lat)])+")"            
        if query_string != '':
            return (full_url + "&" + self.query_start + urllib.parse.quote(query_string, "="))
        else:
            return (full_url + "&" + query_string)
```
With the constructor/class and the buildUrl in place, one can call
for the Url by writing in a cell block
```
my_api.buildUrl()
```

It will pull up a link that the user can use to view the dataset.