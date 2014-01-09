OAuth2 Authentication is activated on the Datacore API.

The Datacore is considered as a resource server so you must fill the Authorization header with the access_token retrieved from OASIS OAuth Authorization Endpoint to be able to operate with it.

**Access is granted only if you have the scope [datacore]** (you can verify that by checking your token on the introspection endpoint)**

To do that you have to fill the header of your request with an Authorization parameter.

This parameter's value will be : Bearer **access_token**

Here are 2 examples showing a failed authentication with a wrong token, and a successful one.

**Failed attempt (access_token = dlkskdjqkjfkld)**
```
curl -H "Authorization: Bearer dlkskdjqkjfkld" http://localhost:8080/dc/type/sample.marka.city
{
   "error":"invalid_token",
   "error_description":"dlkskdjqkjfkld"
}
```

**Successful attempt**
```
curl -H "Authorization: Bearer eyJfdHlwZSI6Ii5BY2Nlc3NUb2tlbiIsImlkIjoiOTlhNzBhYzItZDk\
zNS00Y2MwLTlkMzEtZGRkZTFlODc0MTU5IiwiY3JlYXRpb25UaW1\
lIjoxMzg5Mjc2ODIwNDcxLCJ0MwLWJiMzMtNGY5Ni1iZTIyLTNmZD\
Q4MGUwNWQ1ZiIsInNjb3BlSWRzIjpbImRhdGFjb3JlIiwib3Blbmlk\
Il0sInJlZnJlc2hUb2tlbklkIjpudWxsfQ" http://localhost:8080/dc/type/sample.marka.city
[
   {
      "uri":"http://data-test.oasis-eu.org/dc/type/sample.marka.city/1",
      "version":0,
      "created":"2014-01-09T15:46:41.439+01:00",
      "lastModified":"2014-01-09T15:46:41.439+01:00",
      "createdBy":"Administrator",
      "lastModifiedBy":"Administrator",
      "rdf:type":[
         "sample.marka.city"
      ],
      "id":1,
      "postalCodes":[
         "69001",
         "69002",
         "69003"
      ],
      "name":"Lyon",
      "long":12.0,
      "lat":61.0,
      "country":"http://data-test.oasis-eu.org/dc/type/sample.marka.country/1",
      "population":2000000
   },
   {
      "uri":"http://data-test.oasis-eu.org/dc/type/sample.marka.city/2",
      "version":0,
      "created":"2014-01-09T15:46:41.442+01:00",
      "lastModified":"2014-01-09T15:46:41.442+01:00",
      "createdBy":"Administrator",
      "lastModifiedBy":"Administrator",
      "rdf:type":[
         "sample.marka.city"
      ],
      "id":2,
      "postalCodes":[
         "10243",
         "10245",
         "10247"
      ],
      "name":"Berlin",
      "long":35.0,
      "lat":75.0,
      "country":"http://data-test.oasis-eu.org/dc/type/sample.marka.country/2",
      "population":1000000
   }
]
```