### Welcome to the EPSCOR geoServer date section of the wiki for finding dates how exactly to input them.

Goals for this documentation
* How to add a date to a query


Uses Pandas for inputting dates in
Pandas will attempt to infer the format of the datetime strings in the column
Able to take in multiple ways of writing down the date

***

```
my_api = wicced(data_source = 'cema', max = 10)
print(my_api)
```

Different formats you can write to add a date to a query to send to the geoServer.

Valid formats to add a date to the query to send to the geoServer

```
my_api.addDate('3:34 am February 1, 1970')
```
```
my_api.addDate('February 1, 1970 3:34 am ')
```
```
my_api.addDate('2012-6-6 12:30')
```
```
my_api.addDate('1970 January 1, 3:34 am ')
```
```
my_api.addDate('1970 1, January 3:34 am ')
```
```
my_api.addDate('11:30 am 2-15-2021')
```


### To view the date stored by the API object:

```
my_api.date
```

Any of these dates put in and run will output a timestamp with the date chosen.

![date](https://user-images.githubusercontent.com/58920927/120835410-4b761a80-c532-11eb-9e60-fdc2cbb941aa.PNG)