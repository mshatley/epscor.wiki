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
```
my_api.changeFormat('json')
my_api.format
url = my_api.buildUrl()
```
```
url
```

![json](https://user-images.githubusercontent.com/58920927/121527202-28cb8200-c9c8-11eb-8171-5dfd84aa9397.PNG)

```
my_api.changeFormat('csv')
my_api.format
url = my_api.buildUrl()
```
```
url
```

![csv](https://user-images.githubusercontent.com/58920927/121527248-33861700-c9c8-11eb-8392-b3d5e95fe97c.PNG)

