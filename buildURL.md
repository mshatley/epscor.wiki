### Welcome to the EPSCoR geoServer buildURL section of the wiki

Goals for this documentation
* Put together url strings together to make a fully functional one.

    * buildUrl
      * pulls the input user selections together to create a URL for retreiving data
    ### Params: None
     * Return Value: a string containing the encoded URL
     * constructs query url with parameters as given from above functions.
     * makes a link to query database

With the constructor/class and the buildUrl in place, one can call
for the Url by writing in a cell block
```
my_api.buildUrl()
```

It will pull up a link that the user can use to view the dataset.

![buildURL](https://user-images.githubusercontent.com/58920927/120802299-499b5f80-c510-11eb-8cfe-e6b9a9b371cf.PNG)
