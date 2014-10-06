## Introduction
Reference : [Atol worskhop slides](https://docs.google.com/presentation/d/1v3bFXRlW4xQ6nFv99eV9e6BhIx3i6T0sDBcqR9Pq3tw/edit#slide=id.ge7563015_121)

## How to get an access token

Note : 
* *redirect_uri* should identical in both request.
* The code from the first request is valid only during 1 minute.
* The token is valid during 1 hour.
* For now, *client_secret* has the value of *client_id*.

###Using a Request Bin
Go to [requestb.in](http://requestb.in/) -> Create a RequestBin and copy the bin url (ex : http://requestb.in/10w5acq1).

Don't forget to log in at https://oasis-demo.atolcd.com/a/login before trying to get a code.

Use the following url to get a code using the bin url :
```
https://oasis-demo.atolcd.com/a/auth?redirect_uri=<yourRequestBinUrl>&response_type=code&client_id=29ef97c0-bb33-4f96-be22-3fd480e05d5f&client_secret=29ef97c0-bb33-4f96-be22-3fd480e05d5f&scope=openid%20datacore%20profile%20email
```
Don't forget to change *client_id* and *client_secret* according to your settigns.

Now that we have a code, let's exchange it for a token.
```
curl --include --basic --user <client_id>:<client_secret> \ 
--data-urlencode grant_type=authorization_code \
--data-urlencode redirect_uri=<yourRequestBinUrl> \
--data-urlencode code=<yourCode> \
https://oasis-demo.atolcd.com/a/token
```

### The CURL way

Get a token only with curl and the command line in tree steps.

* **Login**
```
curl -k --include --cookie-jar cookie.txt \
--referer 'https://oasis-demo.atolcd.com/a/login' \
--data-urlencode "u=alice@example.com" \
--data-urlencode "pwd=alice" \
--data-urlencode "_utf8=☃" \
--data-urlencode "continue=https://oasis-demo.atolcd.com/" \
https://oasis-demo.atolcd.com/a/login
```
NB. -k turns off curl's verification of the client certificate which is rarely signed by a CA

* **The Code**
```
curl -XPOST --include \
--cookie cookie.txt \
--data-urlencode "response_type=code" \
--data-urlencode "client_id=29ef97c0-bb33-4f96-be22-3fd480e05d5f" \
--data-urlencode "client_secret=29ef97c0-bb33-4f96-be22-3fd480e05d5f" \
--data-urlencode "scope=openid datacore profile email" \
--data-urlencode "redirect_uri=http://Idonotneedavalid.uri" \
https://oasis-demo.atolcd.com/a/auth
```
The response contains the code :
```
HTTP/1.1 303 See Other
Date: Tue, 08 Apr 2014 08:26:51 GMT
Vary: Cookie
Location: http://Idonotneedavalid.uri?code=eyJpZCI6ImEwYzFlM2FlLTVhMTgtNDI3NS1hNzAyLTAxYjhmODgyODg0Yy9peDFkN1huVTdvLWhyU2t0eTFUbEFnIiwiaWF0IjoxMzk2OTQ1NjExMjAwLCJleHAiOjEzOTY5NDU2NzEyMDB9&
Cache-Control: private
Content-Length: 0
Strict-Transport-Security: max-age=2592000
```
**Beware!** The trailing *&* is not part of the code!

* **Token Time!**
```
curl -XPOST --include \
--basic --user 29ef97c0-bb33-4f96-be22-3fd480e05d5f:29ef97c0-bb33-4f96-be22-3fd480e05d5f \
--data-urlencode "grant_type=authorization_code" \
--data-urlencode "redirect_uri=http://Idonotneedavalid.uri" \
--data-urlencode "code=eyJpZCI6ImEwYzFlM2FlLTVhMTgtNDI3NS1hNzAyLTAxYjhmODgyODg0Yy9peDFkN1huVTdvLWhyU2t0eTFUbEFnIiwiaWF0IjoxMzk2OTQ1NjExMjAwLCJleHAiOjEzOTY5NDU2NzEyMDB9" \
https://oasis-demo.atolcd.com/a/token
```
Which give us :
```
HTTP/1.1 200 OK
Date: Tue, 08 Apr 2014 08:31:08 GMT
Content-Type: application/json
Pragma: no-cache
Cache-Control: no-store
Content-Length: 910
Strict-Transport-Security: max-age=2592000

{
  "access_token":"eyJpZCI6ImM4YTEyYzA5LTJmZDQtNDFmZi1hYzU3LTcxYTA3MmExNTUzZS85OGJmQnFkVmo3ckJXa3BPNEhIZFBRIiwiaWF0IjoxMzk2OTQ1ODY5MTE5LCJleHAiOjEzOTY5NDk0NjkxMTl9",
  "expires_in":3600,
  "id_token":"eyJhbGciOiJSUzI1NiIsImtpZCI6Im9hc2lzLm9wZW5pZC1jb25uZWN0LnB1YmxpYy1rZXkiLCJ0eXAiOiJKV1MifQ.eyJhdWQiOiIyOWVmOTdjMC1iYjMzLTRmOTYtYmUyMi0zZmQ0ODBlMDVkNWYiLCJleHAiOjEzOTY5NDY0NjksImlhdCI6MTM5Njk0NTg2OSwiaXNzIjoiaHR0cHM6Ly9vYXNpcy1kZW1vLmF0b2xjZC5jb20vIiwic3ViIjoiYmIyYzZmNzYtMzYyZi00NmFhLTk4MmMtMWZjNjBkNTRiOGVmIn0.ZmgCdmWYrpp09QINIcC8ewlE8sFDPaXUjWSnnWN_PEIRQHyqJl5RfTWUybpTSQa6RoTWhCFvS26tSkK7yQV3eXo6lCl6oHaiGut6UXGKFOGyAjCztQgLGNgcOB2evP-hndP95ZBIctK2fDqxXsBApp7Z99osyCcQP3MMvEU_R29Odl7rLif-l3UWAd6XgQe36xwV94PaL0A_4jCdJ0lhN2I5kvs7-yTaQh_80krLA4ue0oDADpVYfpDWWfmqimXU01Mj4SJdVrhi1vPbd9CkX2moVLJk1xeMfDdohxz3D7wmXV5eNXqSGiMl8rS_mvdfAb9tMzbdsYeOsgsD8cyBcg",
  "scope":"datacore email openid profile",
  "token_type":"Bearer"
}
```
The token to use is *access_token*.

* **Raw Requests** :

Login :
```
curl --include -k --cookie-jar cookie.txt \
-H 'Accept-Encoding: gzip, deflate' \
--referer 'https://oasis-demo.atolcd.com/a/login' \
--data-urlencode "u=<login>" \
--data-urlencode "pwd=<password>" \
--data-urlencode "_utf8=☃" \
--data-urlencode "continue=https://oasis-demo.atolcd.com/" \
https://oasis-demo.atolcd.com/a/login
# --include to show result body, --cookie-jar to store cookie, -k to avoid invalid cert problems, Accept-Encoding header since Sept. 2014
```
Code :
```
curl -XPOST --include -k --cookie cookie.txt \
--data-urlencode "response_type=code" \
--data-urlencode "client_id=<client_id>" \
--data-urlencode "client_secret=<client_secret>" \
--data-urlencode "scope=openid datacore profile email" \
--data-urlencode "redirect_uri=<uri>" \
https://oasis-demo.atolcd.com/a/auth
```
Token :
```
curl -XPOST --include \
--basic --user <client_id>:<client_secret> \
--data-urlencode "grant_type=authorization_code" \
--data-urlencode "redirect_uri=<uri>" \
--data-urlencode "code=<code>" \
https://oasis-demo.atolcd.com/a/token
```
*uri* should have the same value in both request for code and token

### The Node.Js Path

Required: Link to Code.

### Extras

* Test your token : **/a/userinfo**
```
curl --include -XPOST \
--header "Authorization: Bearer eyJpZCI6ImM4YTEyYzA5LTJmZDQtNDFmZi1hYzU3LTcxYTA3MmExNTUzZS85OGJmQnFkVmo3ckJXa3BPNEhIZFBRIiwiaWF0IjoxMzk2OTQ1ODY5MTE5LCJleHAiOjEzOTY5NDk0NjkxMTl9" \
https://oasis-demo.atolcd.com:443/a/userinfo
```

```
HTTP/1.1 200 OK
Date: Tue, 08 Apr 2014 08:53:55 GMT
Content-Type: application/json
Content-Length: 231
Strict-Transport-Security: max-age=2592000

{
  "birthdate":"1982-03-25",
  "email":"alice@example.com",
  "email_verified":true,
  "family_name":"Legrand",
  "gender":"female",
  "given_name":"Alice",
  "name":"Alice Legrand",
  "sub":"bb2c6f76-362f-46aa-982c-1fc60d54b8ef",
  "updated_at":1393238185
}
```

* Information concerning token using data provider id : **/a/tokeninfo**
```
curl --include -XPOST \
--basic --user <dataProviderID>:<dataProviderSecret> \
--data-urlencode "token_type_hint=access_token" \
--data-urlencode "token=eyJpZCI6IjYwODFiZTI4LTI3NGEtNDExYS04Y2MxLTlkNDdlY2E3Y2MyYi83Wk8xd2xzRG02ei1tTzR6SUlYN1NnIiwiaWF0IjoxMzk2OTQ3MTA3Nzk0LCJleHAiOjEzOTY5NTA3MDc3OTR9" \
https://oasis-demo.atolcd.com/a/tokeninfo
```
Response to request :
```
{
  "active":true,
  "exp":1396950707,
  "iat":1396947107,
  "scope":"datacore",
  "client_id":"29ef97c0-bb33-4f96-be22-3fd480e05d5f",
  "sub":"bb2c6f76-362f-46aa-982c-1fc60d54b8ef",
  "token_type":"Bearer"
}
```
Response on /a/tokeninfo (Taken from Auth presentation september 2013 workshop, google doc) :
```
{
  "active": true, // is valid
  "sub": "113945685385052458154", // user id
  "sub_groups" : [...], // (organization and user ?) groups NOT YET
  "aud": "s6BhdRkqt3",
  "iat": 1370271794, // creation date, convert it on http://www.unixtime.fr
  "exp": 1370275694, // expires, convert it on http://www.unixtime.fr
  "scope": "openid profile",
  "client_id": "s6BhdRkqt3", // application
  "token_type": "s6BhdRkqt3",
}
```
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

[cURL](http://curl.haxx.se/) is a command line tool for transferring data with URL syntax. Some [doc](http://curl.haxx.se/docs/httpscripting.html).