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

