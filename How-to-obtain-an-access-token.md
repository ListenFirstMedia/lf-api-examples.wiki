The purpose of this tutorial is to show how to obtain and access_token. This token is required to make requests. 

So you have:
- client_secret
- client_id

Now you are ready to authenticate!

```python
# pip install requests
import requests
import json

CLIENT_SECRET = '<client_secret>'
CLIENT_ID = '<client_id>'
URL = 'https://auth.listenfirstmedia.com/oauth2/token'

headers = {'content-type': 'application/x-www-form-urlencoded'}
request = {'client_id': CLIENT_ID, 
           'client_secret': CLIENT_SECRET,
           'grant_type': 'client_credentials'}
res = requests.post(URL, data=request, headers=headers)

access_token = None
if res.status_code == 200:
    auth_obj = json.loads(res.text)
    access_token = auth_obj['access_token']
else:
    raise RuntimeError(res.text)
```

Successful Response
```json
{
  "access_token": "<redacted token>",
  "expires_in": 3600,
  "token_type": "Bearer"
}
```