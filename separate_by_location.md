### Welcome to the separate_by_location section of the wiki


* def separate_by_location(dataset, prefix):
    * receives the output of get_full_query_by_month and returns the dataset aligned by time (index)
    * and separated by unique GPS location into features
    ### params
    * dataset    : output of get_full_query_by_month for a single feature
    * prefix     : string to identify the feature 
]

```
red_clay_upper_left = (39.868145, -75.701470)
red_clay_lower_right = (39.706995, -75.607677)

new_dataset = get_full_query_by_month('cema', pd.Timestamp('01-01-2011'), pd.Timestamp('12-31-2011'), red_clay_upper_left, red_clay_lower_right, feature=False)
```

The variable new_dataset will get the full query by month starting at January 1st, 2011 going towards December 31st 2011

Then call upon separate_by_location and the dataset and a string to identify a feature

```
prepared_dataset = separate_by_location(new_dataset, 'prep')
```

```
prepared_dataset
```

![output](https://user-images.githubusercontent.com/58920927/121790324-448f7d80-cbac-11eb-9d6e-972f8f6386a1.PNG)

