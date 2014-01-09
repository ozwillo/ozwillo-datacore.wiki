OAuth2 Authentication is activated on the Datacore API.

The Datacore is considered as a resource server so you must fill the Authorization header with the access_token retrieved from OASIS OAuth Authorization Endpoint to be able to operate with it.

To do that you have to fill the header of your request with an Authorization parameter.
This parameter's value will be : Bearer <access_token>

Here are 2 examples showing a failed authentication with a wrong token, and a successful one.

**Failed attempt (<access_token> = dlkskdjqkjfkld)**
`curl -H "Authorization: Bearer dlkskdjqkjfkld" http://localhost:8080/dc/type/sample.marka.city -v
* About to connect() to localhost port 8080 (#0)
*   Trying 127.0.0.1... connected
> GET /dc/type/sample.marka.city HTTP/1.1
> User-Agent: curl/7.22.0 (i686-pc-linux-gnu) libcurl/7.22.0 OpenSSL/1.0.1 zlib/1.2.3.4 libidn/1.23 librtmp/2.3
> Host: localhost:8080
> Accept: */*
> Authorization: Bearer dlkskdjqkjfkld
> 
< HTTP/1.1 401 Non-Autoris
< Server: Apache-Coyote/1.1
< Cache-Control: no-store
< Pragma: no-cache
< WWW-Authenticate: Bearer realm="oauth", error="invalid_token", error_description="dlkskdjqkjfkld"
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Thu, 09 Jan 2014 14:54:55 GMT
< 
* Connection #0 to host localhost left intact
* Closing connection #0

{"error":"invalid_token","error_description":"dlkskdjqkjfkld"}`

**Successful attempt**
`curl -H "Authorization: Bearer eyJfdHlwZSI6Ii5BY2Nlc3NUb2tlbiIsImlkIjoiOTlhNzBhYzItZDkzNS00Y2MwLTlkMzEtZGRkZTFlODc0MTU5IiwiY3JlYXRpb25UaW1lIjoxMzg5Mjc2ODIwNDcxLCJ0aW1lVG9MaXZlIjozNjAwMDAwLCJzZXJ2aWNlUHJvdmlkZXJJZCI6IjI5ZWY5N2MwLWJiMzMtNGY5Ni1iZTIyLTNmZDQ4MGUwNWQ1ZiIsInNjb3BlSWRzIjpbImRhdGFjb3JlIiwib3BlbmlkIl0sInJlZnJlc2hUb2tlbklkIjpudWxsfQ" http://localhost:8080/dc/type/sample.marka.city -v
* About to connect() to localhost port 8080 (#0)
*   Trying 127.0.0.1... connected
> GET /dc/type/sample.marka.city HTTP/1.1
> User-Agent: curl/7.22.0 (i686-pc-linux-gnu) libcurl/7.22.0 OpenSSL/1.0.1 zlib/1.2.3.4 libidn/1.23 librtmp/2.3
> Host: localhost:8080
> Accept: */*
> Authorization: Bearer eyJfdHlwZSI6Ii5BY2Nlc3NUb2tlbiIsImlkIjoiOTlhNzBhYzItZDkzNS00Y2MwLTlkMzEtZGRkZTFlODc0MTU5IiwiY3JlYXRpb25UaW1lIjoxMzg5Mjc2ODIwNDcxLCJ0aW1lVG9MaXZlIjozNjAwMDAwLCJzZXJ2aWNlUHJvdmlkZXJJZCI6IjI5ZWY5N2MwLWJiMzMtNGY5Ni1iZTIyLTNmZDQ4MGUwNWQ1ZiIsInNjb3BlSWRzIjpbImRhdGFjb3JlIiwib3BlbmlkIl0sInJlZnJlc2hUb2tlbklkIjpudWxsfQ
> 
< HTTP/1.1 200 OK
< Server: Apache-Coyote/1.1
< Set-Cookie: JSESSIONID=298BE53BEA4A6B24ACB9A76AF8D7EC93; Path=/; HttpOnly
< Date: Thu, 09 Jan 2014 15:08:09 GMT
< Content-Type: application/json
< Transfer-Encoding: chunked
< 
* Connection #0 to host localhost left intact
* Closing connection #0
[{"uri":"http://data-test.oasis-eu.org/dc/type/sample.marka.city/1","version":0,"created":"2014-01-09T15:46:41.439+01:00","lastModified":"2014-01-09T15:46:41.439+01:00","createdBy":"Administrator","lastModifiedBy":"Administrator","rdf:type":["sample.marka.city"],"id":1,"postalCodes":["69001","69002","69003"],"name":"Lyon","long":12.0,"lat":61.0,"country":"http://data-test.oasis-eu.org/dc/type/sample.marka.country/1","population":2000000},{"uri":"http://data-test.oasis-eu.org/dc/type/sample.marka.city/2","version":0,"created":"2014-01-09T15:46:41.442+01:00","lastModified":"2014-01-09T15:46:41.442+01:00","createdBy":"Administrator","lastModifiedBy":"Administrator","rdf:type":["sample.marka.city"],"id":2,"postalCodes":["10243","10245","10247"],"name":"Berlin","long":35.0,"lat":75.0,"country":"http://data-test.oasis-eu.org/dc/type/sample.marka.country/2","population":1000000}]`