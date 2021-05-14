### Welcome to the seperate_by_location section of the wiki


* def seperate_by_location(dataset, prefix):
    * receives the output of get_full_query_by_month and returns the dataset aligned by time (index)
    * and separated by unique GPS location into features
    ### params
    * dataset    : output of get_full_query_by_month for a single feature
    * prefix     : string to idenify the feature 
      
```
def seperate_by_location(dataset, prefix):

    df = dataset.copy()
    df['hashable'] = df.geometry.apply(str)
    locs = df.hashable.unique()
    
    df = df.set_index('hashable')
    stations_idx = {i: locs[i] for i in range(len(locs))}
    stations = {}
    for idx, point in enumerate(locs):
#         print(df)
        stat = df[df.index == point].set_index('dtg')['value']
        stat = stat[~stat.index.duplicated(keep='first')]
        stations["{}_{}".format(prefix, idx)] = stat
    joined = pd.concat(stations, axis = 1)
    new_df = joined.sort_index().fillna(method='ffill')
    return new_df
```