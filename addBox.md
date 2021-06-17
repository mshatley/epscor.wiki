### Welcome to the EPSCoR geoServer bounding box section of the wiki

Goals for this documentation
* How to make a bounding box

   * addBox
     * add a bounding box to subset data retreived to a specific area
     ### params:
        * ul_lon - a number representing the Upper-Left longitude
        * ul_lat - a number representing the Upper-Left latitude
        * lr_lon - a number representing the Lower-Right longitude
        * lr_lat - a number representing the Lower-Right latitude

How to actually put the addBox in is put in the coordinates for
upper left longitude, upper left lattitude, lower right longitude
and lower right latitude and and these coordinates in the addBox will
map out an area.

```
api = wicced(max=1000000, data_source='usgs')
api.addDateRange('2011-02-01 00:00', '2011-05-01 00:00')
red_clay_upper_left = (39.868145, -75.701470)
red_clay_lower_right = (39.706995, -75.607677)

api.addBox(red_clay_upper_left[1], red_clay_upper_left[0], red_clay_lower_right[1], red_clay_lower_right[0])

url = api.buildUrl()
df = gpd.read_file(url)
```

```
df
```

![addDateRange](https://user-images.githubusercontent.com/58920927/120807913-79e5fc80-c516-11eb-8864-dd3f91f665e7.PNG)
