### Welcome to the SeparateByLocation section of the wiki


* def SeparateByLocation(dataset, prefix):
    * receives the output of GetFullQueryByMonth and returns the dataset aligned by time (index)
    * and separated by unique GPS location into features
    ### params
    * dataset    : output of GetFullQueryByMonth for a single feature
    * prefix     : string to identify the feature 
]

```
red_clay_upper_left = (39.868145, -75.701470)
red_clay_lower_right = (39.706995, -75.607677)

new_dataset = GetFullQueryByMonth('cema', pd.Timestamp('01-01-2011'), pd.Timestamp('12-31-2011'), red_clay_upper_left, red_clay_lower_right, feature=False)
```

The variable new_dataset will get the full query by month starting at January 1st, 2011 going towards December 31st 2011

Then call upon SeparateByLocation and the dataset and a string to identify a feature

```
prepared_dataset = SeparateByLocation(new_dataset, 'prep')
```

```
prepared_dataset
```

![output](https://user-images.githubusercontent.com/58920927/121790324-448f7d80-cbac-11eb-9d6e-972f8f6386a1.PNG)

