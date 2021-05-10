So you have: 
- api_key
- [access token](https://github.com/ListenFirstMedia/lf-api-examples/wiki/How-to-obtain-an-access-token)

Now you want to fetch some data. Here's how to do that in Python. 

Setup our variables
```python
API_KEY = '<enter_key>'
ACCESS_TOKEN = '<enter_token>'
URL = 'https://api.lfmdev.in/v20200626/analytics/fetch'

headers = {
  "Content-Type": "application/json",
  "X-API-KEY": API_KEY,
  "Authorization": "Bearer " + ACCESS_TOKEN}
```
Configure the request.
```python
request = {
    "dataset_id": "dataset_brand_listenfirst",
    "metrics": [
	"lfm.engagement_score.overall_v2",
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
```
Note the filters parameter. We filter for a single brand view by id. 
You can use [brand views tutorial](https://github.com/ListenFirstMedia/lf-api-examples/wiki/wiki/How-to-list-brand-views) to learn
how to retrieve brand views.

Make the request
```python
res = requests.post(URL, json=request, headers=headers)
if res.status_code == 200:
  response_body = json.loads(res.text)
  return response_body
else:
  raise RuntimeError(res.text)

```
