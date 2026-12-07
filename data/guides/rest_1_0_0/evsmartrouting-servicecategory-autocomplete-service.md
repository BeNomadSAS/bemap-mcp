# REST API, Service version 1.0.0


## EV service category autocomplete
Returns the service categories (kinds of places, such as `HOTEL_MOTEL` or `RESTAURANT`) whose name is the closest to a text typed by the user. The suggestions are sorted from the closest name; names equally close are returned together, so the list may hold more than five names.

These names can be used in the `serviceCategory` expression of the charge time slots of the [EV Smart Routing](index.html#subpage-rest_2_0_0-evsmartrouting-service-v2_0_0.md) service, for example `(HOTEL_MOTEL|RESTAURANT)&!PETROL_STATION`: the server replaces each name with its class ID (see the [Class ID list](index.html#page-sdk-jsiv-classids.md)).

The service requires the `ROLE_EVSMARTROUTING` right.

### Summary
1. Request
 1. Parameters
2. Response
 1. Details of fields
 2. Response samples


### Request
The request must be sent with the HTTP method `GET`.

URI: `/bgis/service/evsmartrouting/servicecategory/autocomplete/1.0`

Example: `/bgis/service/evsmartrouting/servicecategory/autocomplete/1.0?filter=PARK`

The same service is also available at `/bgis/service/evsmartrouting/servicecategory/filter/autocomplete/1.0`.

#### __Parameters__

- `filter`: text typed by the user, compared with the names of the service categories without regard to case. An empty text returns no suggestion.


### Response

#### Details of fields

<a target="_blank" rel="noopener" href="scheme.html?className=com.benomad.bgis.fe.protocol.service.v1_0_0.model.autocomplete.TextAutocompleteResponse">Show the class diagram</a>

```
{"bemap":{"language":"!include","url":"/bgis/service/documentation/1.0/buildclass.md?className=com.benomad.bgis.fe.protocol.service.v1_0_0.model.autocomplete.TextAutocompleteResponse"}}
```

#### Response samples

JSON Sample:
```
{"bemap":{"language":"javascript"}}
{
    "suggestions": [
        "PARKING_GARAGE",
        "OPEN_PARKING_AREA",
        "PARK_AND_RIDE",
        "PARK_AND_RECREATION_AREA",
        "AMUSEMENT_PARK",
        "RENT_A_CAR_PARKING"
    ]
}
```
