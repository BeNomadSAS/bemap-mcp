# Map display with Leaflet (without BeMap JS API)

A minimal raw Leaflet integration. No `bemap.*` JS classes — just `L.map()` with a `L.tileLayer.wms()` source pointing at the BeMap WMS endpoint.

Use this template when you already have a Leaflet build and only need BeNomad tiles. If you also want overlays, services (routing, geocoding, EV), engine portability, or the browser tile cache, build on [`bemap.LeafletMap`](index.html#subpage-jsapi_2_0_0-js-map-leaflet.md) instead.

## JavaScript

```
{"bemap":{"language":"javascript","mapid":"map1","run":true,"hide":true}}
var map = L.map('map1').setView([46.5, 2.5], 6);

// From outside BeMap, load the tiles with the Authorization header (see the example below)
L.tileLayer.wms('/bgis/wms', {
    layers:      'default',
    styles:      '',
    format:      'image/png',
    transparent: false,
    geoserver:   bemap.miniweb.getGeoserver(),
    tiled:       true
}).addTo(map);
```

From outside BeMap, the tiles must be authenticated. Leaflet loads them with `<img>` elements, which cannot send an HTTP header: the tile layer below requests each tile with `fetch` and the `Authorization` header (see [Authentication](index.html#page-authentication.md)).

```
{"bemap":{"language":"javascript","run":false,"hide":false}}
var map = L.map('map1').setView([46.5, 2.5], 6);

// Credentials of your BeMap account, checked on each tile. To check them once: authenticate with the auth API
// (https://<host>/bgis/service/acl/1.0/auth, Authorization header), then send the session identifier it returns
// in the X-Auth-ID header instead (see the Authentication page).
var authHeaders = { 'Authorization': 'Basic ' + btoa('<login>:<password>') };

// WMS tile layer loading each tile with the authentication header
var AuthenticatedWmsLayer = L.TileLayer.WMS.extend({
    createTile: function (coords, done) {
        var tile = document.createElement('img');
        tile.alt = '';
        fetch(this.getTileUrl(coords), { headers: authHeaders })
            .then(function (response) {
                if (!response.ok) {
                    throw new Error('HTTP ' + response.status);
                }
                return response.blob();
            })
            .then(function (blob) {
                var objectUrl = URL.createObjectURL(blob);
                tile.onload = function () {
                    URL.revokeObjectURL(objectUrl);
                    done(null, tile);
                };
                tile.src = objectUrl;
            })
            .catch(function (error) {
                done(error, tile);
            });
        return tile;
    }
});

new AuthenticatedWmsLayer('https://<host>/bgis/wms', {
    layers: 'default',
    styles: '',
    format: 'image/png',
    transparent: false,
    geoserver: 'here',
    tiled: true
}).addTo(map);
```

## HTML

```
{"bemap":{"language":"xml"}}
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
    <link rel="stylesheet" href="dist/leaflet.css">
    <script src="dist/leaflet.js"></script>
</head>
<body>
    <div id="map1" style="height: 500px;"></div>
</body>
</html>
```

## See also

- [`bemap.LeafletMap` reference](index.html#subpage-jsapi_2_0_0-js-map-leaflet.md) — same WMS basemap with `bemap.*` overlays, markers, polylines, and services.
- [Leaflet documentation](https://leafletjs.com/) — full Leaflet API.
- BeMap WMS — [WMS 1.1.1](index.html#page-mapping-wms-1-1-1-getmap.md) · [WMS 1.3.0](index.html#page-mapping-wms-1-3-0-getmap.md) · [BND 1.0.0](index.html#page-mapping-bnd.md).
- [Authentication](index.html#page-authentication.md) — credentials and request signing.
