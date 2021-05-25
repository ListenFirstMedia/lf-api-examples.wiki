So you have: 
- api_key
- [access token](https://github.com/ListenFirstMedia/lf-api-examples/wiki/How-to-obtain-an-access-token)

Now let's list our brands!

Setup our variables.
```python
API_KEY = '<enter_key>'
ACCESS_TOKEN = '<enter_token>'
URL = 'https://listenfirst.io/v20200626/brand_views'

headers = {
  "Content-Type": "application/json",
  "X-API-KEY": API_KEY,
  "Authorization": "Bearer " + ACCESS_TOKEN}

```
Make the request.
```python
res = requests.get(URL, headers=headers)
if res.status_code == 200:
  response_body = json.loads(res.text)
  print(response_body)
else:
  raise RuntimeError(res.text)

```

A successful response!
```json
{
  "records": [
    {
      "id": 61208,
      "name": "1001 Grams (Standard View)",
      "type": "STANDARD",
      "dimensions": {
        "lfm.brand.name": "1001 Grams"
      }
    },
    {
      "id": 97455,
      "name": "100 Anos Tequila (Standard View)",
      "type": "STANDARD",
      "dimensions": {
        "lfm.brand.name": "100 Anos Tequila"
      }
    },
    {
      "id": 60919,
      "name": "100 Bloody Acres (Standard View)",
      "type": "STANDARD",
      "dimensions": {
        "lfm.brand.name": "100 Bloody Acres"
      }
    }
  ]
}
```

Let's say we want to select additional fields. 
```python
params = {
  "fields": "lfm.brand.genre,lfm.brand.programmers"
}
res = requests.get(URL, headers=headers, params=params)
if res.status_code == 200:
  response_body = json.loads(res.text)
  print(response_body)
else:
  raise RuntimeError(res.text)
```

Or we want to filter our results.
```python
filters = [{
  "field": "lfm.brand_view.id",
  "operator": "IN",
  "values": [97455, 60919]
}]

params = {
  "filters": json.dumps(filters)
}
res = requests.get(URL, headers=headers, params=params)
if res.status_code == 200:
  response_body = json.loads(res.text)
  print(response_body)
else:
  raise RuntimeError(res.text)
```
