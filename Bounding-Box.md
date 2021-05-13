### ## Welcome to the EPSCoR geoServer bounding box section of the wiki

Goals for this documentation
* How to make a bounding box

***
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