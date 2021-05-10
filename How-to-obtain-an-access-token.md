The purpose of this tutorial is to show how to obtain and access_token. This token is required to make requests. 

So you have:
- client_secret
- client_id

Now you are ready to authenticate!

```python
# pip install requests
import requests
import json

client_secret = '<client_secret>'
client_id = '<client_id>'
url = 'https://auth.listenfirstmedia.com/oauth2/token'

headers = {'content-type': 'application/x-www-form-urlencoded'}
request = {'client_id': client_id, 
           'client_secret': client_secret,
           'grant_type': 'client_credentials'}
res = requests.post(url, data=request, headers=headers)

access_token = None
if res.status_code == 200:
    auth_obj = json.loads(res.text)
    access_token = auth_obj['access_token']
else:
    raise RuntimeError(res.text)
```
