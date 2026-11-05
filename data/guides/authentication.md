# REST API, BeMap Authentication process



## API end points

The available host environments:

- For the production environment, use `https://bemap-prod.benomad.com/bgis/`.
- For Preproduction environment use `https://bemap-preprod.benomad.com/bgis/`. 
- For testing with the latest version of BeMap use `https://bemap-beta.benomad.com/bgis/`.
- If you host BeMap on your own work station use `https://localhost:8380/bgis/`.

The available protocol end points:

- The service REST API endpoint is `https://[environment]/bgis/service`.
- The WMS protocol endpoint is `https://[environment]/bgis/wms`.
- The BND protocol endpoint is `https://[environment]/bgis/bnd`.



## Authentication

Authentication can be provided in several ways: the `Authorization` HTTP header, the auth API, a login form, or (deprecated) the `appid` and `appcode` URL parameters.

### By HTTP protocol and `Authorization` header

Add the `Authorization` field in the header of your HTTP request with the value "Basic <account:apikey>". The `<account:apikey>` string must be encoded in Base64. 

Example:

1. The `account` is "Aladdin" and the `apikey` is "OpenSesame". These two strings are concatenated with `:` like "Aladdin:OpenSesame".
2. The string "Aladdin:OpenSesame" can now be encoded in Base64. Example "Aladdin:OpenSesame" → Encoding Base64 → "QWxhZGRpbjpPcGVuU2VzYW1l".
3. Now the HTTP header `Authorization` can be added to your request. Example: `Authorization: Basic QWxhZGRpbjpPcGVuU2VzYW1l`.

### By Auth API

1. Authenticate by calling the auth API with the HTTP `Authorization` header: `https://[environment url]/bgis/service/acl/1.0/auth`
2. The API returns the HTTP header `X-Auth-ID` in response.
3. Put the HTTP header `X-Auth-ID` with the value (previously obtained) in the request header to call the REST APIs.

### By Form

1. Perform the authentication by calling the API `https://[environment]/bgis/login` using the HTTP POST method, with the HTTP header `Content-Type` set to `application/x-www-form-urlencoded`
and the form data `username=<your account>`, `password=<your apikey>` and `submit=Connection`. Example: `username=Aladdin&password=OpenSesame&submit=Connection`
2. Get the `SESSION` cookie value from the response.
3. For next requests, set the `SESSION` cookie to the saved value in the HTTP cookie header.

### By request URL

> WARNING: This solution is deprecated; use the authentication API above instead. 

1. Set the value of HTTP header `Content-Type` to `application/x-www-form-urlencoded`.
2. Use the URL: `https://[environment url]/bgis/bnd?appid=[login]&appcode=[password]&[and request parameters...]`.



## Reuse authentication session ID

To avoid authenticating again on subsequent requests, use one of the solutions below.

### By HTTP header `X-Auth-ID`

To avoid the authentication process for next requests, you can use the HTTP header `X-Auth-ID`.

1. See the process chapter Authentication → By Auth API to get the `X-Auth-ID` value.
2. Put the HTTP header `X-Auth-ID` with the value (previously obtained) in the request header to call the REST APIs.

### By Cookie

To avoid the authentication process for next requests, you can use the cookie `SESSION`.

1. See the process chapter Authentication → By Form to get the cookie `SESSION` value.
2. For next requests, set the `SESSION` cookie to the saved value in the HTTP cookie header.
