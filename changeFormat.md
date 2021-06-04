Welcome to the EPSCoR geoServer changeFormat section of the wiki

Goals for this documentation
* select a different format for the returned data 

 * changeFormat
    ### params:
      * format - a string containing the desired format

A user can check what format they are currently on by writing

```
my_api.format
```

It will output application/json or csv, one can change it by
writing in a new cell block.

```
my_api.changeFormat('csv')
```
or for application/json
```
my_api.changeFormat('application/json')
```

When a user calls upon the buildUrl function by writing

A user can see in the Url that the outputFormat is whatever format they decided on choosing