OAuth2 Authentication is activated on the Datacore API.

The Datacore is considered as a resource server so you must fill the Authorization header with the access_token retrieved from OASIS OAuth Authorization Endpoint to be able to operate with it.

To do that you have to fill the header of your request with an Authorization parameter.

This parameter's value will be : Bearer **access_token**

Here are 2 examples showing a failed authentication with a wrong token, and a successful one.

**Failed attempt (access_token = dlkskdjqkjfkld)**
< curl -H "Authorization: Bearer dlkskdjqkjfkld" http://localhost:8080/dc/type/sample.marka.city
{"error":"invalid_token","error_description":"dlkskdjqkjfkld"} >

**Successful attempt**
