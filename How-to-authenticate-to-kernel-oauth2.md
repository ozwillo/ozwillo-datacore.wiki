## Introduction
reference : Atol worskhop slides https://docs.google.com/presentation/d/1v3bFXRlW4xQ6nFv99eV9e6BhIx3i6T0sDBcqR9Pq3tw/edit#slide=id.ge7563015_121


## How to get an access token manually
Go to [requestb.in](http://requestb.in/) -> Create a RequestBin and copy the bin url (ex : http://requestb.in/10w5acq1).

Use the following url to get a code using the bin url :
```
https://oasis-demo.atolcd.com/a/auth?response_type=code&client_id=29ef97c0-bb33-4f96-be22-3fd480e05d5f&client_secret=29ef97c0-bb33-4f96-be22-3fd480e05d5f&scope=openid%20datacore%20profile%20email&redirect_uri=<yourRequestBinUrl>
```

Now that we have a code, let's exchange it for a token

```
curl --include --basic --user <client_id>:<client_secret> \ 
--data-urlencode grant_type=authorization_code \
--data-urlencode redirect_uri=<yourRequestBinUrl> \
--data-urlencode code=<yourCode> \
https://oasis-demo.atolcd.com/a/token
```
As an example :
```
curl --include --basic --user 29ef97c0-bb33-4f96-be22-3fd480e05d5f:29ef97c0-bb33-4f96-be22-3fd480e05d5f \
--data-urlencode grant_type=authorization_code \
--data-urlencode redirect_uri=http://requestb.in/10w5acq1 \
--data-urlencode code=eyJpZCI6Ijg4Yjg5ZTYxLTNmODMtNGU3My1hMmEwLWMyY2M4ZmM2MmI5Ni9VbjJpRTFzbEd1Rnc2TzZLRTdiRWNRIiwiaWF0IjoxMzk2NjI1NzYwNDQ3LCJleHAiOjEzOTY2MjU4MjA0NDd9 \
https://oasis-demo.atolcd.com/a/token
```

If everything goes well, we should receive a valid token:
```
{
  "access_token":"eyJpZCI6IjM0NGI4MmMzLTlmOTktNDllOS1iNzBmLWMwYWNhMzMwYThiNy8xcktyRi1FUmtXUEpOWDUzbW96YU9RIiwiaWF0IjoxMzk2NjI3MjU3MzgyLCJleHAiOjEzOTY2MzA4NTczODJ9",
  "expires_in":3600,
  "id_token":"eyJhbGciOiJSUzI1NiIsImtpZCI6Im9hc2lzLm9wZW5pZC1jb25uZWN0LnB1YmxpYy1rZXkiLCJ0eXAiOiJKV1MifQ.eyJhdWQiOiIyOWVmOTdjMC1iYjMzLTRmOTYtYmUyMi0zZmQ0ODBlMDVkNWYiLCJleHAiOjEzOTY2Mjc4NTcsImlhdCI6MTM5NjYyNzI1NywiaXNzIjoiaHR0cHM6Ly9vYXNpcy1kZW1vLmF0b2xjZC5jb20vIiwic3ViIjoiYmIyYzZmNzYtMzYyZi00NmFhLTk4MmMtMWZjNjBkNTRiOGVmIn0.cEBX7gVl44GmmbJIDUpOFsF9T-8ZYyoD2nfbL7mcpWm96wzRaAM9v5d9SS36MiOBpSzLT8Mnp3XfusM7AQLKNa1YVUNL3tZgNTLV1InzF5IqGFV3DSQTCzrdi62nXfVx11SWPqAjTP1eBodhRChSOWa0Sr31ggiRou-5AmdEacpQnP8UEicuaxk_-vmOZnQEZp977CBgqz252aqUMgGDUEZbXuxOQS7qOqMS32a09IyWI1oE58tFzP7qOHLlWBWFqk0Bp0X4GddX7lYrM7r4fQEpdQtv-raGvT5ApgrLJ0ZaT-ilxELWrdn8rpjkG7RK_UZMQ4cpOzKAziJsuFhG2A",
  "scope":"datacore email openid profile",
  "token_type":"Bearer"
}
```
Note : 
* *redirect_uri* should identical in both request.
* The code from the first request is valid only during 1 minute.
* The token is valid during 1 hour.


Retour (repris de la présentation Auth sept workshop google doc) :

    {
       "active": true, // is valid
       "sub": "113945685385052458154", // user id
       "sub_groups" : ..., // (organization and user ?) groups NOT YET
       "aud": "s6BhdRkqt3",
       "iat": 1370271794, // creation date, convert it on http://www.unixtime.fr
       "exp": 1370275694, // expires, convert it on http://www.unixtime.fr
       "scope": "openid profile",
       "client_id": "s6BhdRkqt3", // application
       "token_type": "s6BhdRkqt3",
    }


## How to refresh an (expirable, not expired) access token
(from tbroyer mail answer to agiraudon, TODO translate & clean)
Vous pouvez demander un refresh token avec le scope "offline_access", ça simplifie la récupération d'un nouvel access token une fois le premier expiré:

    curl --include --basic --user 29ef97c0-bb33-4f96-be22-3fd480e05d5f:password \
         --data-urlencode grant_type=refresh_token                              \
         --data-urlencode refresh_token=${refresh_token}                        \
         https://oasis-demo.atolcd.com/a/token

Ça permet aussi de demander des access tokens avec moins de "scopes" que l'access token initial (e.g. sans "datacore"):

    curl --include --basic --user 29ef97c0-bb33-4f96-be22-3fd480e05d5f:password \
         --data-urlencode grant_type=refresh_token                              \
         --data-urlencode refresh_token=${refresh_token}                        \
         --data-urlencode scope=openid                                          \
         https://oasis-demo.atolcd.com/a/token

## Response from introspection endpoint (with sub_groups)
```
{
    "active": true, 
    "exp": 1389630073, 
    "iat": 1389626473, 
    "scope": "datacore", 
    "client_id": "29ef97c0-bb33-4f96-be22-3fd480e05d5f",
    "sub": "bb6ef3d9-a2b2-47d8-92ac-a59001e45ed3", 
    "token_type": "Bearer",
    "sub_groups": [ 
        "ec6452d5-d852-4f76-a82a-3bd67d748ddd" 
    ] 
} 
```

## Tools

Postman / request manager (POST&GET) via Google Chrome (extension) : https://chrome.google.com/webstore/detail/postman-rest-client/fdmmgilgnpjigdojojpjoooidkmcomcm

RequestBin / if you need to get the result of a webhook or oauth2 request : http://requestb.in/