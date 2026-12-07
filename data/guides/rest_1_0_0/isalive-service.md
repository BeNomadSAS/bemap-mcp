# REST API, Service version 1.0.0


## Is alive service
Checks that the services of a geoserver answer: the server runs a set of tests (map data, road network and rendering engine for the BeNomad engine, or the availability of the external geocoder, depending on the configuration of the geoserver) and returns their result.

Use it to monitor the availability of BeMap for your account, for example from a supervision tool.

### Summary
1. Request
 1. Parameters
2. Response
 1. HTTP status
 2. Details of fields
 3. Response samples


### Request
The request can be sent with the HTTP method `GET` or `POST`. It requires the `ROLE_GEOSERVERINFO` right.

**Sample with `GET`:**

URI: `/bgis/service/isalive/1.0`

Example: `/bgis/service/isalive/1.0?geoserver=default`

**Sample with `POST`:**

End-point URI: `/bgis/service/isalive/1.0`.

HTTP header: `Content-Type: application/json`.

POST data:
```
{"bemap":{"language":"javascript"}}
{
    "geoserver": "default"
}
```

#### __Parameters__

- `geoserver`: optional, name of the geoserver to check. A geoserver is a reference to the server configuration; it can be selected in the left menu of the documentation page. It is also provided by the account configuration.
- `switchIndex` (`GET`) or `swidx` (`POST`): deprecated, optional, index of the geoserver configuration to use when the geoserver has several. Default value is `0`.

<a target="_blank" rel="noopener" href="scheme.html?className=com.benomad.bgis.fe.protocol.service.v1_0_0.model.ServiceRequest">Show the class diagram</a>

```
{"bemap":{"language":"!include","url":"/bgis/service/documentation/1.0/buildclass.md?className=com.benomad.bgis.fe.protocol.service.v1_0_0.model.ServiceRequest"}}
```



### Response

#### HTTP status

- `200 OK`: every test passed (`scoreCounter` equals `testCounter`).
- `424 Failed Dependency`: at least one test failed; `reason` tells which one.

#### Details of fields

<a target="_blank" rel="noopener" href="scheme.html?className=com.benomad.bgis.be.model.georesponse.IsAliveGeoResponse">Show the class diagram</a>

```
{"bemap":{"language":"!include","url":"/bgis/service/documentation/1.0/buildclass.md?className=com.benomad.bgis.be.model.georesponse.IsAliveGeoResponse"}}
```



#### Response samples

JSON Sample:
```
{"bemap":{"language":"javascript"}}
{
    "status": true,
    "testCounter": 4,
    "scoreCounter": 4,
    "reason": null
}
```
