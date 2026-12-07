# REST API, Service version 1.0.0


## Charging station brand services
Two services return the brands (operators and networks) of the charging stations known by a provider:

- the brand list returns every brand;
- the brand autocomplete returns the brands matching a text typed by the user.

The brand names are the values of the `pool.brand` field of the [charging station filters](index.html#page-chargingstation-filter-v2.md), used by the [Charging Stations](index.html#subpage-rest_1_0_0-chargingstation-search-service.md) and the [EV Smart Routing](index.html#subpage-rest_2_0_0-evsmartrouting-service-v2_0_0.md) services, for example `pool.brand == Ionity`.

Both services require the `ROLE_CHARGINGSTATION` or `ROLE_EVSMARTROUTING` right.

### Summary
1. Brand list
 1. Request
 2. Response
2. Brand autocomplete
 1. Request
 2. Response


### Brand list

#### Request
The request must be sent with the HTTP method `GET`.

URI: `/bgis/service/chargingstation/brand/1.0/list`

Example: `/bgis/service/chargingstation/brand/1.0/list?providerName=ecoMovement`

##### __Parameters__

- `providerName`: name of the charging station provider whose brands are returned.
- `geoServer`: optional, define the geoserver to use. A geoserver is a reference to the server configuration. It can be selected in the left menu of the documentation page. It is also provided by the account configuration.

#### Response

<a target="_blank" rel="noopener" href="scheme.html?className=com.benomad.bgis.fe.protocol.service.v1_0_0.model.chargingStation.ChargingStationBrandResponse">Show the class diagram</a>

```
{"bemap":{"language":"!include","url":"/bgis/service/documentation/1.0/buildclass.md?className=com.benomad.bgis.fe.protocol.service.v1_0_0.model.chargingStation.ChargingStationBrandResponse"}}
```

JSON Sample:
```
{"bemap":{"language":"javascript"}}
{
    "brands": [
        "Allego",
        "Electra",
        "Fastned",
        "Ionity",

. . .

        "Tesla"
    ]
}
```


### Brand autocomplete

#### Request
The request must be sent with the HTTP method `GET`.

URI: `/bgis/service/chargingstation/brand/autocomplete/1.0`

Example: `/bgis/service/chargingstation/brand/autocomplete/1.0?providerName=ecoMovement&input=ion`

##### __Parameters__

- `providerName`: name of the charging station provider whose brands are searched.
- `input`: text typed by the user, compared with the brand names.
- `geoServer`: optional, define the geoserver to use (see the brand list).

#### Response

<a target="_blank" rel="noopener" href="scheme.html?className=com.benomad.bgis.fe.protocol.service.v1_0_0.model.autocomplete.TextAutocompleteResponse">Show the class diagram</a>

```
{"bemap":{"language":"!include","url":"/bgis/service/documentation/1.0/buildclass.md?className=com.benomad.bgis.fe.protocol.service.v1_0_0.model.autocomplete.TextAutocompleteResponse"}}
```

JSON Sample:
```
{"bemap":{"language":"javascript"}}
{
    "suggestions": [
        "Ionity"
    ]
}
```
