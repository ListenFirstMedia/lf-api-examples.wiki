So you have: 
- api_key
- [access token](https://github.com/ListenFirstMedia/lf-api-examples/wiki/How-to-obtain-an-access-token)

Now let's list our brands!

```python
API_KEY = '<enter_key>'
ACCESS_TOKEN = '<enter_token>'
URL = 'https://api.lfmdev.in/v20200626/brand_views'

headers = {
  "Content-Type": "application/json",
  "X-API-KEY": API_KEY,
  "Authorization": "Bearer " + ACCESS_TOKEN}

res = requests.get(URL, headers=headers)
if res.status_code == 200:
  response_body = json.loads(res.text)
  return response_body
else:
  raise RuntimeError(res.text)

```

A successful response
```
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
      "id": 7677,
      "name": "1001 Inventions (Custom View)",
      "type": "CUSTOM",
      "dimensions": {
        "lfm.brand.name": "1001 Inventions"
      }
    },
    {
      "id": 97454,
      "name": "100 Anos Tequila (Custom View)",
      "type": "CUSTOM",
      "dimensions": {
        "lfm.brand.name": "100 Anos Tequila"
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
      "id": 5252,
      "name": "100 Bloody Acres (Custom View)",
      "type": "CUSTOM",
      "dimensions": {
        "lfm.brand.name": "100 Bloody Acres"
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

