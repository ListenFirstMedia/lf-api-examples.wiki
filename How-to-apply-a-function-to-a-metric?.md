The API supports the application of functions to metrics. Functions can be entered via the `metrics` parameter in the request.

```JSON
{"metrics": [
    "youtube.channel_video.views_c",                                                                                                                                                                    
    {                                                                                                                                                                                                   
       "field": "youtube.channel_video.views_c",                                                                                                                                                       
       "fn": {                                                                                                                                                                                         
              "name": "share"                                                                                                                                                                             
        }                                                                                                                                                                                               
    },                                                                                                                                                                                                 ]}
```
Note the two different ways to specify a metric. The pure `field.id` and a JSON object. The JSON object can take a `fn` attribute to apply a function to the field specified. In the above example the `share` function is applied.

## Share

Share is used to specify the metric contribution a particular row has to the overall result set.
See above for an example.

## Rank

Rank is used to specify the position of a particular row, based on some metric,  in the overall result set.

```JSON
{"metrics": [                                                                                                                                                                
    {                                                                                                                                                                                                   
       "field": "youtube.channel_video.views_c",                                                                                                                                                       
       "fn": {                                                                                                                                                                                         
              "name": "rank"                                                                                                                                                                             
        }                                                                                                                                                                                               
    }
]}                                                                                                                                                                                      
```
## Change

Change is used to specify the difference between adjacent rows for the given metric. A common use case is to determine change of a metric in a time series result.

```JSON
{"metrics": [                                                                                                                                                                
    {                                                                                                                                                                                                   
       "field": "youtube.channel_video.views_c",                                                                                                                                                       
       "fn": {                                                                                                                                                                                         
              "name": "change",
              "order_by": ["lfm.fact.date_str"],
              "partition_by": ["lfm.brand_view.id"]                                                                                                                                     
        }                                                                                                                                                                                               
    }
]}                                                                                                                                                                                      
```

The above will compute the change in the `youtube.channel_video.views_c` metric for a given `lfm.brand_view.id` across adjacent `lfm.fact.date_str`.

## Change Percent

This is similar to change but normalizes change as change percentage.

```JSON
{"metrics": [                                                                                                                                                                
    {                                                                                                                                                                                                   
       "field": "youtube.channel_video.views_c",                                                                                                                                                       
       "fn": {                                                                                                                                                                                         
              "name": "change_perc",
              "order_by": ["lfm.fact.date_str"],
              "partition_by": ["lfm.brand_view.id"]                                                                                                                                     
        }                                                                                                                                                                                               
    }
]}                                                                                                                                                                                      
```






