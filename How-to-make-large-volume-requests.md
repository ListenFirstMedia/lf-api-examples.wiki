This tutorial will introduce you to our fetch job endpoints. These endpoints allow for large queries and are not subject
to the strict timeout and row limit requirements of the fetch endpoint. 

So you have: 
- api_key
- [access token](https://github.com/ListenFirstMedia/lf-api-examples/wiki/How-to-obtain-an-access-token)

Setup our variables
```python
API_KEY = '<enter_key>'
ACCESS_TOKEN = '<enter_token>'
URL = 'https://listenfirst.io/v20200626/analytics/fetch_job'

headers = {
  "Content-Type": "application/json",
  "X-API-KEY": API_KEY,
  "Authorization": "Bearer " + ACCESS_TOKEN}
```

Configure the request.
```python
request = {
    "fetch_params": {
        "dataset_id": "dataset_brand_listenfirst",
        "metrics": [
	   "lfm.engagement_score.overall",
         ],
        "start_date": "2020-10-11",
        "end_date": "2020-10-13",
        "filters": [
	   {  "field": "lfm.brand_view.id",
	      "operator": "IN",
	      "values": [9321]
	   }
        ],
        "group_by": [
	   "lfm.fact.date_str",
           "lfm.brand_view.id"
        ]
    }
}
```

Make the request
```python
res = requests.post(URL, json=request, headers=headers)
if res.status_code == 200:
  response_body = json.loads(res.text)
  return print(response_body)
else:
  raise RuntimeError(res.text)
```

Sample Response
```python
{"record":{"id":2603,"state":"created"}}
```

This shows us that our request was valid and our job has been created.
Store the id from the response above.
We can check the status of our request using the id. 
```python
id = 2603
res = requests.get(URL + "/" + str(id), json=request, headers=headers)
if res.status_code == 200:
  response_body = json.loads(res.text)
  return print(response_body)
else:
  raise RuntimeError(res.text)
```
If the job has begun processing the response will be as follows.
```python
{"record":{"id":2603,"state":"in_progress",...}}
```

If the job is completed and ready to download it can be done as follows
```python
response_body = json.loads(res.text)                                                 
if response_body['record']['state'] == 'completed':                                                                                                    
  for url in response_body['record']['page_urls']:                                 
    res = requests.get(url)                                                      
    print(res.text)                                                              
```
Each file will return a response like that of [fetch endpoint](https://github.com/ListenFirstMedia/lf-api-examples/wiki/How-to-get-data-for-metrics)