### Welcome to the EPSCoR geoServer bounding box section of the wiki

Goals for this documentation
* How to make a bounding box

   * addBox
     * add a bounding box to subset data retreived to a specific area
     ### params:
        * ul_lon - a number representing the Upper-Left longitude
        * ul_lat - a number representing the Upper-Left latitude
        * lr_lon - a number representing the Lower-Right longitudece, but then now t
        * lr_lat - a number representing the Lower-Right latitude

```
def addBox(self, ul_lon, ul_lat, lr_lon, lr_lat):
        ## addBox: add coordinates to map out
        ## an area. ul_lon and ul_lat is upper
        ## left part of the box and lr_lon, lr_lat
        ## is lower right part of box.
        ## Value are numbers
        self.ul_lon = ul_lon
        self.ul_lat = ul_lat
        self.lr_lon = lr_lon
        self.lr_lat = lr_lat
```