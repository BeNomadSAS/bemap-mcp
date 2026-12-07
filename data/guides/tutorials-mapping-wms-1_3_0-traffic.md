# 🚦 Display traffic info tiles with WMS

This tutorial shows how to display **real-time traffic information** on a map with the BeMap **WMS** endpoint: roads coloured according to the current traffic conditions, drawn as a transparent layer on top of your basemap.

The first part explains the request and its parameters. The second part gives ready-to-run examples with **Leaflet**, **OpenLayers** and the **BeMap JS API**, with the traffic refreshed automatically.

## Contents

1. How it works
2. The parameters to use
3. A complete request
4. Refreshing the traffic automatically
5. Example with Leaflet
6. Example with OpenLayers
7. Example with the BeMap JS API
8. Troubleshooting



## 1. How it works

Traffic information is not a separate service: it is a **rendering style** of the WMS `GetMap` operation, named `traffic`.

* The basemap is requested as usual (`STYLES=default`, opaque).
* The traffic is requested **with the same URL**, only with `STYLES=traffic` and a transparent background. The server returns tiles where only the roads carrying traffic information are drawn; everything else is transparent.
* The client stacks the traffic layer **above** the basemap.

```
 ┌───────────────────────────────┐
 │ Traffic layer                 │  STYLES=traffic, TRANSPARENT=true, FORMAT=image/png24
 ├───────────────────────────────┤
 │ Basemap                       │  STYLES=default, TRANSPARENT=false
 └───────────────────────────────┘
```

Traffic tiles are **never cached** by the server: each request is rendered with the latest traffic data received by BeMap. The server refreshes its traffic data periodically (every 4 minutes with the default configuration).

The **browser** keeps a traffic tile for a short time only: it is sent with `Cache-Control: max-age=60` (default configuration), against `max-age=3600` for the basemap tiles. The **map client**, however, never reloads a tile it has already loaded: on a map that stays open, the traffic must be reloaded by your code. Section 4 shows how, with a time stamp parameter.



## 2. The parameters to use

Only three parameters differ from a basemap request: `STYLES`, `TRANSPARENT` and `FORMAT`.

| Parameter | Value | Why |
|-----------|-------|-----|
| `SERVICE` | `WMS` | Mandatory. |
| `VERSION` | `1.3.0` | Recommended. `1.1.1` works too (use `SRS` instead of `CRS`). |
| `REQUEST` | `GetMap` | Mandatory. Operation returning an image. |
| **`STYLES`** | **`traffic`** | **Selects the traffic rendering.** This is the key parameter. |
| `LAYERS` | `default` | Same value as for the basemap. |
| **`TRANSPARENT`** | **`true`** | **Everything that is not traffic becomes transparent**, so the basemap stays visible underneath. |
| **`FORMAT`** | **`image/png24`** | **24-bit PNG with alpha channel**: smooth, semi-transparent roads. `image/png` also works, with a reduced palette. Do not use `image/jpeg` (no transparency). |
| `geoserver` | e.g. `default` | BeMap extra parameter. Use the **same geo-server as your basemap**, so that the traffic roads match the basemap roads exactly. |
| `CRS` | `EPSG:3857` | Web Mercator, as used by Leaflet, OpenLayers and most web maps. |
| `BBOX` | `minx,miny,maxx,maxy` | Area of the tile, in `CRS` units. Computed by the map client. |
| `WIDTH` / `HEIGHT` | `256` / `256` | Tile size, in pixels. |
| `TILED` | `true` | Not a WMS parameter: sent by OpenLayers / Leaflet and ignored by BeMap. Harmless. |
| `_t` | e.g. `14801853` | Optional, recommended. Time stamp ignored by BeMap, used to reload the traffic tiles. See section 4. |

In short, compared with the basemap:

```
STYLES=default  →  STYLES=traffic
TRANSPARENT=false  →  TRANSPARENT=true
FORMAT=image/png  →  FORMAT=image/png24
```

Authentication is the standard BeMap one (HTTP `Authorization: Basic`, `X-Auth-ID`, `SESSION` cookie, or the deprecated `appid` / `appcode` URL parameters). See the [authentication page](index.html#page-authentication.md). The account needs the mapping right.

> 📌 The `traffic` style is available only on geo-servers where BeMap traffic information is enabled. On a geo-server without it, the server silently falls back to the **default style**: you get a full opaque basemap instead of the traffic overlay (see section 8).



## 3. A complete request

One 256 × 256 traffic tile over the centre of Paris (tile `z = 12`, `x = 2074`, `y = 1409`):

```
{"bemap":{"language":"request"}}
GET ${HOST_URL}/bgis/wms?SERVICE=WMS&VERSION=1.3.0&REQUEST=GetMap&geoserver=default&LAYERS=default&STYLES=traffic&FORMAT=image%2Fpng24&TRANSPARENT=true&WIDTH=256&HEIGHT=256&CRS=EPSG%3A3857&BBOX=254382.43013306707%2C6242153.477880634%2C264166.36975356966%2C6251937.417501137
```

With cURL:

```
curl -o traffic.png \
  -H "Authorization: Basic <base64 of account:apikey>" \
  "https://bemap.benomad.com/bgis/wms?SERVICE=WMS&VERSION=1.3.0&REQUEST=GetMap&geoserver=default&LAYERS=default&STYLES=traffic&FORMAT=image%2Fpng24&TRANSPARENT=true&WIDTH=256&HEIGHT=256&CRS=EPSG%3A3857&BBOX=254382.43013306707%2C6242153.477880634%2C264166.36975356966%2C6251937.417501137"
```

The response is a PNG image (`Content-Type: image/png`). Opened on its own it looks almost empty: only the coloured roads are drawn, on a transparent background. That is expected — it is meant to be displayed over a basemap.

On error, the server answers a WMS service exception (XML by default) **with status `200`**: check the `Content-Type`, not the status.

> 💡 You never have to compute `BBOX` yourself when you use a map client: Leaflet and OpenLayers build one request per tile. For the formulas, see the [satellite tutorial](index.html#page-tutorials-mapping-wms-1_3_0-satellite.md), section 4.



## 4. Refreshing the traffic automatically

Two caches stand between the server and the screen:

* **The map client** keeps the tiles it has already loaded, and only requests a tile when it enters the view. On a map that stays open, the traffic is never reloaded.
* **The browser** keeps every image it receives, for as long as its `Cache-Control` header allows. BeMap sends `max-age=60, must-revalidate` with the traffic images and `max-age=3600, must-revalidate` with the basemap images (default configuration): within that time, the browser displays the image again **without asking the server**.

The answer is a time stamp parameter, here `_t`, added to the traffic requests and changed periodically. BeMap ignores it, but each new value changes the tile URLs: the map client reloads its traffic tiles, and the browser fetches them from the server.

Do not use `Date.now()` directly: **round the time stamp to a refresh period**.

```
{"bemap":{"language":"javascript","run":false,"hide":false}}
var TRAFFIC_PERIOD = 2 * 60 * 1000;   // 2 minutes, in milliseconds

// Same value for every request of the current period
function trafficTime() {
    return Math.floor(Date.now() / TRAFFIC_PERIOD);
}
```

| `_t` value | Effect |
|------------|--------|
| None | On a map that stays open, the traffic is never reloaded. |
| `Date.now()` | Always fresh, but the browser cache is useless: every pan or zoom back reloads every tile. |
| **`trafficTime()`** | **Fresh within one period, and the tiles of the current period are still served from the browser cache.** |

The recipe is the same with every map client:

1. Set `_t: trafficTime()` **when the traffic layer is created**.
2. Every `TRAFFIC_PERIOD`, give `_t` the new `trafficTime()` value: the client reloads the traffic tiles in view.

The server refreshes its traffic data every 4 minutes by default: a period of 2 to 5 minutes is a good compromise. The three examples below apply this recipe; their live maps show the time of the last refresh.



## 5. Example with Leaflet

Two `L.tileLayer.wms` layers on the same endpoint: the basemap first, the traffic second. `setParams()` changes the time stamp and redraws the traffic layer.

```
{"bemap":{"language":"javascript","mapid":"mapTrafficLeaflet","run":true,"hide":true}}
var trafficLeafletEl = document.getElementById('mapTrafficLeaflet');
trafficLeafletEl.style.height = '420px';

var TRAFFIC_PERIOD = 2 * 60 * 1000;
function trafficTime() {
    return Math.floor(Date.now() / TRAFFIC_PERIOD);
}

var mapTrafficLeaflet = L.map(trafficLeafletEl).setView([48.85693, 2.3412], 11);

L.tileLayer.wms('/bgis/wms', {
    version:     '1.3.0',
    geoserver:   bemap.miniweb.getGeoserver(),
    layers:      'default',
    styles:      'default',
    format:      'image/png',
    transparent: false,
    tiled:       true,
    maxZoom:     20
}).addTo(mapTrafficLeaflet);

var trafficLeaflet = L.tileLayer.wms('/bgis/wms', {
    version:     '1.3.0',
    geoserver:   bemap.miniweb.getGeoserver(),
    layers:      'default',
    styles:      'traffic',
    format:      'image/png24',
    transparent: true,
    tiled:       true,
    maxZoom:     20,
    _t:          trafficTime()
}).addTo(mapTrafficLeaflet);

trafficLeafletEl.insertAdjacentHTML('afterend', '<p class="bemap-demo-caption"></p>');
var trafficLeafletInfo = trafficLeafletEl.nextElementSibling;
function trafficLeafletShowTime() {
    trafficLeafletInfo.textContent = 'Traffic loaded at ' + new Date().toLocaleTimeString()
        + ', refreshed every 2 minutes.';
}
trafficLeafletShowTime();

var trafficLeafletTimer = setInterval(function() {
    if (!document.body.contains(trafficLeafletEl)) {   // page left: stop refreshing
        clearInterval(trafficLeafletTimer);
        return;
    }
    trafficLeaflet.setParams({ _t: trafficTime() });
    trafficLeafletShowTime();
}, TRAFFIC_PERIOD);
```

```
{"bemap":{"language":"javascript","run":false,"hide":false}}
var TRAFFIC_PERIOD = 2 * 60 * 1000;   // refresh period: 2 minutes

function trafficTime() {
    return Math.floor(Date.now() / TRAFFIC_PERIOD);
}

var map = L.map('map1').setView([48.85693, 2.3412], 11);

// From outside the BeMap host, see the authentication note below.
var wmsUrl = 'https://<host>/bgis/wms';

// 1. Basemap
var basemap = L.tileLayer.wms(wmsUrl, {
    version:     '1.3.0',
    geoserver:   'default',
    layers:      'default',
    styles:      'default',
    format:      'image/png',
    transparent: false,
    tiled:       true,
    maxZoom:     20
}).addTo(map);

// 2. Traffic, on top of the basemap
var traffic = L.tileLayer.wms(wmsUrl, {
    version:     '1.3.0',
    geoserver:   'default',      // same geo-server as the basemap
    layers:      'default',
    styles:      'traffic',      // traffic rendering
    format:      'image/png24',  // PNG with alpha channel
    transparent: true,           // transparent background
    tiled:       true,
    maxZoom:     20,
    _t:          trafficTime()   // time stamp, ignored by BeMap
}).addTo(map);

// 3. Automatic refresh: new time stamp, new URLs, tiles redrawn
setInterval(function() {
    traffic.setParams({ _t: trafficTime() });
}, TRAFFIC_PERIOD);

// Optional: a switch to show / hide the traffic
L.control.layers({ 'Map': basemap }, { 'Traffic': traffic }).addTo(map);
```

Leaflet's `geoserver` and `_t` options are not WMS options: Leaflet forwards them as is in the query string, which is exactly what BeMap expects.



## 6. Example with OpenLayers

Two `ol.layer.Tile` layers backed by `ol.source.TileWMS`. OpenLayers uses WMS `1.3.0` by default. `updateParams()` changes the time stamp and reloads the traffic tiles; the previous tiles stay displayed until the new ones arrive.

```
{"bemap":{"language":"javascript","mapid":"mapTrafficOl","run":true,"hide":true}}
var trafficOlEl = document.getElementById('mapTrafficOl');
trafficOlEl.style.height = '420px';

var TRAFFIC_PERIOD = 2 * 60 * 1000;
function trafficTime() {
    return Math.floor(Date.now() / TRAFFIC_PERIOD);
}

var trafficOl = new ol.layer.Tile({
    source: new ol.source.TileWMS({
        url: '/bgis/wms',
        params: {
            'geoserver':   bemap.miniweb.getGeoserver(),
            'LAYERS':      'default',
            'STYLES':      'traffic',
            'FORMAT':      'image/png24',
            'TRANSPARENT': true,
            'TILED':       true,
            '_t':          trafficTime()
        }
    })
});

var mapTrafficOl = new ol.Map({
    target: 'mapTrafficOl',
    layers: [
        new ol.layer.Tile({
            source: new ol.source.TileWMS({
                url: '/bgis/wms',
                params: {
                    'geoserver':   bemap.miniweb.getGeoserver(),
                    'LAYERS':      'default',
                    'STYLES':      'default',
                    'FORMAT':      'image/png',
                    'TRANSPARENT': false,
                    'TILED':       true
                }
            })
        }),
        trafficOl
    ],
    view: new ol.View({
        projection: 'EPSG:3857',
        center: ol.proj.transform([2.3412, 48.85693], 'EPSG:4326', 'EPSG:3857'),
        zoom: 11,
        minZoom: 3,
        maxZoom: 20
    })
});

trafficOlEl.insertAdjacentHTML('afterend', '<p class="bemap-demo-caption"></p>');
var trafficOlInfo = trafficOlEl.nextElementSibling;
function trafficOlShowTime() {
    trafficOlInfo.textContent = 'Traffic loaded at ' + new Date().toLocaleTimeString()
        + ', refreshed every 2 minutes.';
}
trafficOlShowTime();

var trafficOlTimer = setInterval(function() {
    if (!document.body.contains(trafficOlEl)) {   // page left: stop refreshing
        clearInterval(trafficOlTimer);
        return;
    }
    trafficOl.getSource().updateParams({ '_t': trafficTime() });
    trafficOlShowTime();
}, TRAFFIC_PERIOD);
```

```
{"bemap":{"language":"javascript","run":false,"hide":false}}
var TRAFFIC_PERIOD = 2 * 60 * 1000;   // refresh period: 2 minutes

function trafficTime() {
    return Math.floor(Date.now() / TRAFFIC_PERIOD);
}

// From outside the BeMap host, see the authentication note below.
var wmsUrl = 'https://<host>/bgis/wms';

// 1. Basemap
var basemap = new ol.layer.Tile({
    source: new ol.source.TileWMS({
        url: wmsUrl,
        params: {
            'VERSION':     '1.3.0',
            'geoserver':   'default',
            'LAYERS':      'default',
            'STYLES':      'default',
            'FORMAT':      'image/png',
            'TRANSPARENT': false,
            'TILED':       true
        }
    })
});

// 2. Traffic, on top of the basemap
var traffic = new ol.layer.Tile({
    source: new ol.source.TileWMS({
        url: wmsUrl,
        params: {
            'VERSION':     '1.3.0',
            'geoserver':   'default',     // same geo-server as the basemap
            'LAYERS':      'default',
            'STYLES':      'traffic',     // traffic rendering
            'FORMAT':      'image/png24', // PNG with alpha channel
            'TRANSPARENT': true,          // transparent background
            'TILED':       true,
            '_t':          trafficTime()  // time stamp, ignored by BeMap
        }
    })
});

var map = new ol.Map({
    target: 'map1',
    layers: [basemap, traffic],           // order matters: traffic last
    view: new ol.View({
        projection: 'EPSG:3857',
        center: ol.proj.transform([2.3412, 48.85693], 'EPSG:4326', 'EPSG:3857'),
        zoom: 11,
        maxZoom: 20
    })
});

// 3. Automatic refresh: new time stamp, new URLs, tiles reloaded
setInterval(function() {
    traffic.getSource().updateParams({ '_t': trafficTime() });
}, TRAFFIC_PERIOD);

// Optional: show / hide the traffic
traffic.setVisible(false);
traffic.setVisible(true);
```

> 📌 **Authentication from outside the BeMap host.** Each tile request must be authenticated. On a page served by your own application, fetch the tiles through your back end (which adds the `Authorization: Basic` header) so that the key never reaches the browser, or use a custom tile loader (`tileLoadFunction` in OpenLayers, a subclass of `L.TileLayer.WMS` in Leaflet) that sends the header. The `appid` / `appcode` URL parameters still work but are deprecated: they put the key in every tile URL.



## 7. Example with the BeMap JS API

With the [BeMap JS API](index.html#subpage-jsapi_2_0_0-js-mapping-display-traffic.md) the traffic overlay is a single `bemap.BemapLayer` with `styles: 'traffic'`. The library builds the WMS URL, adds the authentication from the `bemap.Context` and keeps the layer above the basemap. The same code runs on `bemap.LeafletMap` and on `bemap.OlMap`.

`bemap.BemapLayer` takes no extra WMS parameter, and `map.refreshLayer()` does not change the tile URLs: it does not reliably reload the traffic tiles. The time stamp is therefore set on the engine layer created by `map.addLayer()`, `trafficLayer.native`: an `L.TileLayer.WMS` with `bemap.LeafletMap`, an `ol.layer.Tile` with `bemap.OlMap`.

```
{"bemap":{"language":"javascript","mapid":"mapTrafficBemap","run":true,"hide":true}}
$(document).ready(function() {
    var el = document.getElementById('mapTrafficBemap');
    el.style.height = '420px';

    var TRAFFIC_PERIOD = 2 * 60 * 1000;
    function trafficTime() {
        return Math.floor(Date.now() / TRAFFIC_PERIOD);
    }

    var miniweb = bemap['miniweb'];
    var map = new bemap.LeafletMap(bemapMainCtx, 'mapTrafficBemap')
        .backgroundLayers(miniweb.getGeoservers())
        .defaultOverlayLayers()
        .move(2.3412, 48.85693, 11);
    map.switchBackgroundLayer(miniweb.getGeoserver());

    var trafficLayer = new bemap.BemapLayer({
        name:      'traffic',
        geoserver: miniweb.getGeoserver(),
        styles:    'traffic',
        format:    'image/png24'
    });
    map.addLayer(trafficLayer);

    el.insertAdjacentHTML('afterend', '<p class="bemap-demo-caption"></p>');
    var info = el.nextElementSibling;

    function refreshTraffic() {
        var t = trafficTime();
        if (trafficLayer.native.setParams) {
            trafficLayer.native.setParams({ _t: t });
        } else {
            trafficLayer.native.getSource().updateParams({ '_t': t });
        }
        info.textContent = 'Traffic loaded at ' + new Date().toLocaleTimeString()
            + ', refreshed every 2 minutes.';
    }

    refreshTraffic();
    var timer = setInterval(function() {
        if (!document.body.contains(el)) {   // page left: stop refreshing
            clearInterval(timer);
            return;
        }
        refreshTraffic();
    }, TRAFFIC_PERIOD);

    miniweb.onChangeGeoserver(function(gs) { map.switchBackgroundLayer(gs); });
});
```

```
{"bemap":{"language":"javascript","run":false,"hide":false}}
var TRAFFIC_PERIOD = 2 * 60 * 1000;   // refresh period: 2 minutes

function trafficTime() {
    return Math.floor(Date.now() / TRAFFIC_PERIOD);
}

var ctx = new bemap.Context({
    login:     'your-login',
    password:  'your-password',
    host:      'bemap.benomad.com',
    secure:    true,
    geoserver: 'default'
});

// Basemap — replace bemap.LeafletMap with bemap.OlMap to switch engine
var map = new bemap.LeafletMap(ctx, 'map1')
    .defaultLayers()
    .move(2.3412, 48.85693, 11);   // longitude, latitude, zoom

// Traffic overlay
var trafficLayer = new bemap.BemapLayer({
    name:      'traffic',
    geoserver: ctx.geoserver,
    styles:    'traffic',
    format:    'image/png24'
});
map.addLayer(trafficLayer);

// Automatic refresh, on the engine layer created by addLayer()
function refreshTraffic() {
    var t = trafficTime();
    if (trafficLayer.native.setParams) {
        trafficLayer.native.setParams({ _t: t });                  // bemap.LeafletMap
    } else {
        trafficLayer.native.getSource().updateParams({ '_t': t }); // bemap.OlMap
    }
}

refreshTraffic();                              // at creation
setInterval(refreshTraffic, TRAFFIC_PERIOD);   // then every period

// Show / hide
trafficLayer.setVisible(false);
trafficLayer.setVisible(true);
```

Load the engine bundle that matches the class you instantiate:

```
{"bemap":{"language":"xml"}}
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
    <link rel="stylesheet" href="dist/leaflet.css">
    <link rel="stylesheet" href="dist/bemap-js-api.css">
    <script src="dist/leaflet.js"></script>
    <script src="dist/bemap-js-api.min.js"></script>
</head>
<body>
    <div id="map1" style="height: 500px;"></div>
</body>
</html>
```

> 📌 `bemap.MapLibreMap` draws BeNomad vector tiles and does not use this WMS overlay. See the [traffic overlay reference](index.html#subpage-jsapi_2_0_0-js-mapping-display-traffic.md).



## 8. Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| The traffic layer hides the basemap (full map, opaque) | `STYLES=traffic` not available on this geo-server: the server falls back to the default style | Check that traffic is enabled for the geo-server, or use another geo-server. Contact your BeNomad account manager |
| The traffic layer has a white background | `TRANSPARENT` missing or `false`, or `FORMAT=image/jpeg` | Send `TRANSPARENT=true` and `FORMAT=image/png24` |
| Traffic roads are shifted from the basemap roads | Basemap and traffic use different geo-servers | Use the same `geoserver` value for both layers |
| The traffic is drawn under the basemap | Layer order | Add the traffic layer **after** the basemap |
| The traffic never changes, or is still the old one after a page reload | Tiles kept by the map client or by the browser | Add the `_t` time stamp and change it periodically (section 4) |
| No roads drawn at all | No traffic event in the area, or traffic data not available for this country | Try a dense area at rush hour (e.g. Paris, zoom 11–14) |
| `Invalid Format` | Unsupported `FORMAT` | `image/png24` or `image/png` |
| `401` or a login page is returned | Missing or invalid credentials | See [authentication](index.html#page-authentication.md) |



## See also

* [WMS 1.3.0 — GetMap](index.html#page-mapping-wms-1-3-0-getmap.md) · [WMS 1.1.1 — GetMap](index.html#page-mapping-wms-1-1-1-getmap.md) — the complete parameter reference.
* [Traffic graphic styles with OpenLayers](index.html#page-examples-mapping-display-ol4-traffic.md) — the OpenLayers playground.
* [Traffic overlay — `bemap.BemapLayer`](index.html#subpage-jsapi_2_0_0-js-mapping-display-traffic.md) — BeMap JS API reference.
* [Get a satellite image with WMS 1.3.0](index.html#page-tutorials-mapping-wms-1_3_0-satellite.md) — tile grid and `BBOX` formulas.
* [Map display with Leaflet](index.html#page-examples-mapping-display-leaflet-raw.md) · [Map display with OpenLayers](index.html#page-examples-mapping-display-ol4.md) — basemap templates.
* [Authentication](index.html#page-authentication.md) — credentials and request signing.
