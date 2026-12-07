# REST API, Service version 1.0.0


## Mapping service
Returns a map image of an area: the image size, the projection, the map layers, the image format and the icons drawn on the map can be set.

To display an interactive map (tiles, zoom, pan), prefer the [WMS protocol](index.html#page-mapping-wms-1-3-0-getmap.md) or the [BeMap JS API](index.html#page-mapping-display-map.md). This service returns a single image, for example to insert a map into a report or an e-mail.

### Summary
1. Request
 1. Parameters
2. Response
 1. Details of fields
 2. Response samples


### Request
The request must be sent with the HTTP method `POST` and the HTTP header `Content-Type` set to `application/json`. It requires the `ROLE_MAPPING` right.

**Sample:**

End-point URI: `/bgis/service/mapping/1.0`.

HTTP header: `Content-Type: application/json`.

POST data:
```
{"bemap":{"language":"javascript"}}
{
    "boundingBox": {
        "minLon": 2.25,
        "minLat": 48.81,
        "maxLon": 2.42,
        "maxLat": 48.9
    },
    "width": 512,
    "height": 512,
    "imageFileFormat": "PNG",
    "icons": [
        {
            "coordinate": {
                "lon": 2.3412,
                "lat": 48.85693
            },
            "symbolId": "ffffff00"
        }
    ]
}
```

All coordinates are defined by longitude and latitude, see the [coordinate system](index.html#page-glossary-coordinate_system.md) glossary for more details.



#### __Parameters__

- `boundingBox`: the area to draw, given by its minimal and maximal longitudes and latitudes (WGS 84).
- `width` and `height`: size of the image in pixels, from 1 to 4,096 (see the [request limits](index.html#page-authentication.md)).
- `imageFileFormat`: `PNG`, `GIF` or `JPEG`.
- `projection`: projection of the image, for example `EPSG:4326` (WGS 84) or `EPSG:900913` (Web Mercator).
- `layers`: names of the map layers to draw. The available layers depend on the geoserver, see the [Geo server](index.html#subpage-rest_1_0_0-geoserverinfo-service.md) service.
- `styles`: name of the map style, for example `benomadLight`, `benomadGrayLevel`, `darkblue`, `nopoi` or `roads` (see the [map styles](index.html#page-examples-mapping-display-ol4-styles.md) example, where they are given as the WMS `STYLES` parameter). Only the first name of the list is used; without a style, or with an unknown name, the map is drawn with the default style of the geoserver.
- `icons`: icons drawn on the map, each with its `coordinate` and its `symbolId`.
- `transparency`: `true` to make the background of the image transparent.
- `backgroundColor`: color made transparent when `transparency` is `true`, as a hexadecimal RGB string `#RRGGBB`, for example `"#FFFFFF"`. By default, the transparent color of the map style.
- `ifModifiedSince`: date in milliseconds since 1970-01-01 (UTC). When the map has not changed since this date, the response sets `notModifiedSince` to `true` and carries no image.
- `outputLanguage`: ISO 639-1 language code of the labels of the map, for example `fr`.
- `geoserver`: optional, name of the geoserver to use. A geoserver is a reference to the server configuration; it can be selected in the left menu of the documentation page. It is also provided by the account configuration.

<a target="_blank" rel="noopener" href="scheme.html?className=com.benomad.bgis.fe.protocol.service.v1_0_0.model.mapping.MappingRequest">Show the class diagram</a>

```
{"bemap":{"language":"!include","url":"/bgis/service/documentation/1.0/buildclass.md?className=com.benomad.bgis.fe.protocol.service.v1_0_0.model.mapping.MappingRequest"}}
```



### Response

#### Details of fields

The image is returned in the `image` field, encoded in Base64.

<a target="_blank" rel="noopener" href="scheme.html?className=com.benomad.bgis.fe.protocol.service.v1_0_0.model.mapping.MappingResponse">Show the class diagram</a>

```
{"bemap":{"language":"!include","url":"/bgis/service/documentation/1.0/buildclass.md?className=com.benomad.bgis.fe.protocol.service.v1_0_0.model.mapping.MappingResponse"}}
```



#### Response samples

JSON Sample (the Base64 content of the image is shortened):
```
{"bemap":{"language":"javascript"}}
{
    "width": 512,
    "height": 512,
    "imageFileFormat": "PNG",
    "compressedFormat": "NONE",
    "lastModified": 1764150000000,
    "notModifiedSince": false,
    "image": "iVBORw0KGgoAAAANSUhEUgAAAgAAAAIACAYAAAD0eNT6AAAg...",
    "outputLanguage": "fr"
}
```

To display the image in a web page, use a data URL, for example `<img src="data:image/png;base64,iVBORw0KGgo...">`.
