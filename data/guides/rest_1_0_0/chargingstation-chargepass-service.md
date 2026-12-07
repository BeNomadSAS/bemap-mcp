# REST API, Service version 1.0.0


## Charge pass service
The service returns a list of charge pass information.

Charge passes can be used with the [Charging Stations](index.html#subpage-rest_1_0_0-examples-charging-station-service-v1_0_0.md) service (see the [API Charging Stations](index.html#subpage-rest_1_0_0-chargingstation-search-service.md))
and the [EV Smart Routing](index.html#subpage-rest_2_0_0-examples-evsmartrouting-service-v2_0_0.md) service (see the [API EV Smart Routing](index.html#subpage-rest_2_0_0-evsmartrouting-service-v2_0_0.md)).



### Request
The request must be sent with the HTTP method `GET`.

Sample:
URI: `/bgis/service/chargingstation/chargepass/1.0/list`

Example: `/bgis/service/chargingstation/chargepass/1.0/list?providerName=ecoMovement`

#### __Parameters__

- `providerName`: Name of the charge pass provider whose charge pass list is returned.
- `geoServer`: Optional, define the geoserver to use. A geoserver is a reference to the server configuration. It can be selected in the left menu of the documentation page. It is also provided by the account configuration. 


### Response

#### Details of fields

<a target="_blank" rel="noopener" href="scheme.html?className=com.benomad.bgis.fe.protocol.service.v1_0_0.model.chargingStation.ChargingStationChargePassResponse">Show the class diagram</a>

```
{"bemap":{"language":"!include","url":"/bgis/service/documentation/1.0/buildclass.md?className=com.benomad.bgis.fe.protocol.service.v1_0_0.model.chargingStation.ChargingStationChargePassResponse"}}
```

#### Response samples

JSON Sample:
```
{
  "chargePasses": [
    {
      "hashId": "32cb6f255139b61f36708abf8c3cc4c9",
      "networkName": "RCN",
      "title": "Ad hoc",
      "currency": "EUR",
      "subscriptionType": "n/a",
      "subscriptionFeeExclVat": 0
    },
    {
      "hashId": "7637702e95b24bef906350a0f0cf513f",
      "networkName": "Autel",
      "title": "OCPI Tariff Adhoc price",
      "currency": "EUR",
      "subscriptionType": "n/a",
      "subscriptionFeeExclVat": 0
    },

. . .
    
    {
      "hashId": "b774604ea286ff2dd535bdddeb744b4d",
      "networkName": "Ulys",
      "title": "Abonne",
      "currency": "EUR",
      "subscriptionType": "n/a",
      "subscriptionFeeExclVat": 0
    }
  ]
}
```


## Charge pass autocomplete service
The service returns the charge passes matching a text typed by the user, with the same fields as the charge pass list. It requires the `ROLE_CHARGINGSTATION` or `ROLE_EVSMARTROUTING` right.

### Request
The request must be sent with the HTTP method `GET`.

URI: `/bgis/service/chargingstation/chargepass/1.0/autocomplete`

Example: `/bgis/service/chargingstation/chargepass/1.0/autocomplete?providerName=ecoMovement&input=ionity`

#### __Parameters__

- `providerName`: name of the charge pass provider whose charge passes are searched.
- `input`: text typed by the user, compared with the charge passes.
- `geoServer`: optional, define the geoserver to use (see the charge pass list).

### Response

The response has the same structure as the charge pass list (`ChargingStationChargePassResponse`), restricted to the charge passes matching `input`.
