# REST API, BeMap Authentication process



## API end points

The available host environments:

- For the production environment, use `https://bemap-prod.benomad.com/bgis/`.
- For Preproduction environment use `https://bemap-preprod.benomad.com/bgis/`. 
- For testing with the latest version of BeMap use `https://bemap-beta.benomad.com/bgis/`.
- If you host BeMap on your own work station use `https://localhost:8380/bgis/`.

The available protocol endpoints:

- The service REST API endpoint is `https://[environment]/bgis/service`.
- The WMS protocol endpoint is `https://[environment]/bgis/wms`.
- The BND protocol endpoint is `https://[environment]/bgis/bnd`.



## Request limits

Every request (REST services, WMS, BND) is checked before its processing. A request out of these limits is rejected with the error code `InvalidRequestException` and a message telling which value is wrong:

- Coordinates in WGS 84: latitude between -90 and 90, longitude between -180 and 180. The bounding boxes are brought back within these limits.
- Numbers: `NaN` and infinite values are rejected.
- Texts: at most 10,000 characters.
- Lists: at most 100,000 items.
- Map images: width and height of at most 4,096 pixels.
- Request body: at most 50 MB (HTTP status 413 beyond).

Invalid types and values (text instead of a number, unknown value of a list of values, malformed JSON) are also rejected, with a message giving the field.



## Authentication

Authentication can be provided in several ways: the `Authorization` HTTP header, the auth API or a login form.

> **_WARNING:_** Never put the credentials in the URL of a request: URLs are written in the logs of the proxies, servers and browsers.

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
3. For the next requests, set the `SESSION` cookie to the saved value in the HTTP cookie header.

### Map tiles in a browser (Leaflet, OpenLayers)

Leaflet and OpenLayers load the map tiles with `<img>` elements, which cannot send an HTTP header. Load the tiles with a tile loader that requests them with `fetch` and the `Authorization` header (or the `X-Auth-ID` header, see below):

- OpenLayers: the `tileLoadFunction` option of the tile source. See [Map display with OpenLayers](index.html#page-examples-mapping-display-ol4.md).
- Leaflet: a tile layer whose `createTile` method uses `fetch`. See [Map display with Leaflet](index.html#page-examples-mapping-display-leaflet-raw.md).
- BeMap JS API: set the `login` and `password` of `bemap.Context`, or use its proxy mode. See [Security proxy](index.html#subpage-jsapi_2_0_0-security-proxy.md).

The browser can send these headers to BeMap from another origin (CORS): `Authorization` and `X-Auth-ID` are allowed in the requests, and `X-Auth-ID` is readable in the responses.

> **_NOTE:_** The credentials written in the code of a web page are readable by its users. For a public page, call BeMap from your server or through a proxy that adds the credentials (see the proxy mode of the BeMap JS API).



## Reuse authentication session ID

To avoid authenticating again on subsequent requests, use one of the solutions below.

### By HTTP header `X-Auth-ID`

To avoid the authentication process for next requests, you can use the HTTP header `X-Auth-ID`.

1. See the process chapter Authentication → By Auth API to get the `X-Auth-ID` value.
2. Put the HTTP header `X-Auth-ID` with the value (previously obtained) in the request header to call the REST APIs.

`X-Auth-ID` is a session identifier: the user or the remote machine must first authenticate with the auth API (with its credentials in the `Authorization` header), then send the returned value. The session expires after a period without request.

This is the recommended solution for the map tiles: the credentials are checked once by the auth API, instead of on each tile.

When the session has expired, BeMap redirects the request to its login page. With `fetch`, the redirection is followed: the response has the `redirected` property set to `true` and an HTML content instead of the expected image or JSON. Call the auth API again to get a new `X-Auth-ID`, then send the request again.

### By Cookie

To avoid the authentication process for next requests, you can use the cookie `SESSION`.

1. See the process chapter Authentication → By Form to get the cookie `SESSION` value.
2. For the next requests, set the `SESSION` cookie to the saved value in the HTTP cookie header.



## Account details

To know what the authenticated account may use, call the account details API with the HTTP method `GET`: `https://[environment]/bgis/service/acl/1.0/account/details`, authenticated like any other request (`Authorization` header, `X-Auth-ID` header or `SESSION` cookie).

The former URI `https://[environment]/bgis/service/acl/1.0/user/details` remains available for backward compatibility; use `/bgis/service/acl/1.0/account/details` in new developments.

The response gives:

- `username`: the account name;
- `rights`: the rights of the account, for example `ROLE_ROUTING` for the routing service;
- `geoservers`: the geoservers the account may use (`key`: name to send in the `geoserver` parameter of the requests, `value`: title, `byDefault`: `true` for the geoserver used when the request does not name one);
- `chargingStationProviders`: the charging station providers the account may use, with the same fields (`key` is the name to send in the `providers` of the charging station requests).

<a target="_blank" rel="noopener" href="scheme.html?className=com.benomad.bgis.fe.protocol.service.v1_0_0.model.acl.AclDetailsResponse">Show the class diagram</a>

```
{"bemap":{"language":"!include","url":"/bgis/service/documentation/1.0/buildclass.md?className=com.benomad.bgis.fe.protocol.service.v1_0_0.model.acl.AclDetailsResponse"}}
```

JSON Sample (the lists depend on the account and on the environment):
```
{"bemap":{"language":"javascript"}}
{
    "username": "Aladdin",
    "rights": [
        "ROLE_GEOCODING",
        "ROLE_ROUTING",
        "ROLE_CHARGINGSTATION"
    ],
    "geoservers": [
        {
            "key": "default",
            "value": "BeNomad",
            "byDefault": true
        }
    ],
    "chargingStationProviders": [
        {
            "key": "ecoMovement",
            "value": "Eco-Movement",
            "byDefault": true
        }
    ]
}
```


## End the session

To close a session opened by the auth API (`X-Auth-ID`) or by the form (`SESSION` cookie), call the logout API with the HTTP method `GET`: `https://[environment]/bgis/service/acl/1.0/logout`, with the `X-Auth-ID` header or the `SESSION` cookie of the session.

The session is invalidated, its cookies are expired, and the API returns:

```
{"bemap":{"language":"javascript"}}
{
    "message": "Logout done"
}
```

A request sent later with the same `X-Auth-ID` or `SESSION` value must authenticate again. Close the sessions you no longer use, for example when the user of your application logs out.
