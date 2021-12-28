The API allows a user to do time shifting. Time shifting behavior allows for the comparison of entities while normalizing for the time elapsed. 

An example use case is as follows. A brand releases a movie on `2020-01-01` while another brand releases a movie on `2020-03-01`. We would like to compare how many youtube video views each brand got up to 5 days after the respective releases and 4 days before.

In order to do this is the api, firstly we have to input the dates for the given brand. It can be done as follows:
```JSON
{
        "user_data": {                                                                                                                                                                                      
                       "brand_key_dates":                                                                                                                                                                   
                        { "columns": ["lfm.brand_view.id", "lfm.brand.key_date"],                                                                                                                           
                          "records": [[2842, "2020-01-01"],
                                      [4018, "2020-03-01"]]                                                                                                                                                 
                        }                                                                                                                                                                                   
                     }                                                                                                                                                                                      
}
```
Secondly we can specify 5 days after the key date and 4 days before the key date as:
```JSON
{
        "start_date": "{{nDaysBeforeKeyDate 4}}",                                                                                                                                                           
        "end_date": "{{nDaysSinceKeyDate 5}}",    
}
```
The final request will look like:
```JSON
{ 
        "dataset_id": "dataset_brand_youtube",                                                                                                                                                             
        "start_date": "{{nDaysBeforeKeyDate 4}}",                                                                                                                                                           
        "end_date": "{{nDaysSinceKeyDate 5}}",                                                                                                                                                              
        "group_by": ["lfm.brand_view.id", "lfm.brand.key_date_days_since"],                                                                                                                                 
        "metrics": ["youtube.channel_video.views_c"],                                                                                                                                                                 
        "filters": [{"field": "lfm.brand_view.id",                                                                                                                                                          
                      "operator": "IN",                                                                                                                                                                     
                      "values": [2842, 4018] }],
       "user_data": {                                                                                                                                                                                      
                       "brand_key_dates":                                                                                                                                                                   
                        { "columns": ["lfm.brand_view.id", "lfm.brand.key_date"],                                                                                                                           
                          "records": [[2842, "2020-01-01"],
                                      [4018, "2020-03-01"]]                                                                                                                                                 
                        }                                                                                                                                                                                   
                     }
}  
```