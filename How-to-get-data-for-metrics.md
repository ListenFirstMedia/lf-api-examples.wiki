So you have: 
- api_key
- [access token](https://github.com/ListenFirstMedia/lf-api-examples/wiki/How-to-obtain-an-access-token)

Now you want to fetch some data. Here's how to do that in Python. 

Setup our variables
```python
API_KEY = '<enter_key>'
ACCESS_TOKEN = '<enter_token>'
URL = 'https://listenfirst.io/v20200626/analytics/fetch'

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
```
Note the filters parameter. We filter for a single brand view by id. 
You can use [brand views tutorial](https://github.com/ListenFirstMedia/lf-api-examples/wiki/How-to-list-brand-views) to learn
how to retrieve brand views.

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
```json
{
  "columns": [
    {
      "id": "lfm.fact.date_str",
      "name": "Fact Date",
      "class": "DIMENSION",
      "data_type": "DATETIME"
    },
    {
      "id": "lfm.brand_view.id",
      "name": "Brand View ID",
      "class": "DIMENSION",
      "data_type": "INTEGER"
    },
    {
      "id": "lfm.engagement_score.overall",
      "name": "ListenFirst Digital Audience Rating",
      "class": "METRIC",
      "data_type": "INTEGER"
    }
  ],
  "records": [
    [
      "2020-10-11",
      9321,
      1000
    ],
    [
      "2020-10-12",
      9321,
      2000
    ],
    [
      "2020-10-13",
      9321,
      1500
    ]
  ],  
  "page": 1,
  "has_more_pages": false
}

```