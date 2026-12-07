# Map display with OpenLayers (without BeMap JS API)

A minimal raw OpenLayers integration. No `bemap.*` JS classes — just `ol.Map` with a `TileWMS` source pointing at the BeMap WMS endpoint.

Use this template when you already have an OpenLayers build and only need BeNomad tiles. If you also want overlays, services (routing, geocoding, EV), engine portability, or the browser tile cache, build on [`bemap.OlMap`](index.html#subpage-jsapi_2_0_0-js-map-openlayers.md) instead.

## JavaScript

```
{"bemap":{"language":"javascript","mapid":"map1","run":true,"hide":true}}
var map = new ol.Map({
    target: 'map1',
    view: new ol.View({
        projection: 'EPSG:3857',
        center: ol.proj.transform([2.5, 46.5], 'EPSG:4326', 'EPSG:3857'),
        zoom: 6,
        minZoom: 3,
        maxZoom: 20
    })
});

var layer = new ol.layer.Tile({
    source: new ol.source.TileWMS({
        // From outside BeMap, load the tiles with the Authorization header (see the example below)
        url: '/bgis/wms',
        params: {
            'geoserver': bemap.miniweb.getGeoserver(),   // follows the sidebar Geo-server selector
            'LAYERS':    'default',
            'STYLES':    '',
            'TILED':     true,
            'TRANSPARENT': false
        }
    })
});

map.addLayer(layer);
```

From outside BeMap, the tiles must be authenticated. OpenLayers loads them with `<img>` elements, which cannot send an HTTP header: the `tileLoadFunction` below requests each tile with `fetch` and the `Authorization` header (see [Authentication](index.html#page-authentication.md)).

```
{"bemap":{"language":"javascript","run":false,"hide":false}}
var map = new ol.Map({
    target: 'map1',
    view: new ol.View({
        projection: 'EPSG:3857',
        center: ol.proj.fromLonLat([2.5, 46.5]),
        zoom: 6
    })
});

// Credentials of your BeMap account, checked on each tile. To check them once: authenticate with the auth API
// (https://<host>/bgis/service/acl/1.0/auth, Authorization header), then send the session identifier it returns
// in the X-Auth-ID header instead (see the Authentication page).
var authHeaders = { 'Authorization': 'Basic ' + btoa('<login>:<password>') };

map.addLayer(new ol.layer.Tile({
    source: new ol.source.TileWMS({
        url: 'https://<host>/bgis/wms',
        params: {
            geoserver: 'here',
            LAYERS: 'default',
            STYLES: '',
            TILED: true,
            TRANSPARENT: false
        },
        // Loads each tile with the authentication header
        tileLoadFunction: function (tile, src) {
            fetch(src, { headers: authHeaders })
                .then(function (response) {
                    if (!response.ok) {
                        throw new Error('HTTP ' + response.status);
                    }
                    return response.blob();
                })
                .then(function (blob) {
                    var image = tile.getImage();
                    var objectUrl = URL.createObjectURL(blob);
                    image.onload = function () {
                        URL.revokeObjectURL(objectUrl);
                    };
                    image.src = objectUrl;
                })
                .catch(function () {
                    tile.setState(3); // TileState.ERROR
                });
        }
    })
}));
```

## HTML

```
{"bemap":{"language":"xml"}}
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
    <link rel="stylesheet" href="dist/ol.css">
    <script src="dist/ol.js"></script>
</head>
<body>
    <div id="map1" style="height: 500px;"></div>
</body>
</html>
```

## See also

- [`bemap.OlMap` reference](index.html#subpage-jsapi_2_0_0-js-map-openlayers.md) — same WMS basemap with `bemap.*` overlays, markers, polylines, and services.
- [OpenLayers documentation](http://openlayers.org/) — full OL API.
- BeMap WMS — [WMS 1.1.1](index.html#page-mapping-wms-1-1-1-getmap.md) · [WMS 1.3.0](index.html#page-mapping-wms-1-3-0-getmap.md) · [BND 1.0.0](index.html#page-mapping-bnd.md).
- [Authentication](index.html#page-authentication.md) — credentials and request signing.
