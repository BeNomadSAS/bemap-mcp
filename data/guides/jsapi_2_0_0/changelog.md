<span class="bemap-tag">Reference</span>

# What's new

<p class="bemap-tagline">Every release of the BeMap JS API, newest first — what changed, and what it means for your application.</p>

<div class="bemap-callout">
<strong>On the version numbers.</strong> The current line is <strong>2.0.x</strong>. During development this work was numbered <code>2.7.x</code>, and some older documents mention a <code>v2.8</code> that was never published — everything they describe shipped in <strong>2.0.0</strong>. If you see those numbers anywhere, you are looking at a superseded document.
</div>

## At a glance

<ul class="bemap-glance">
<li><strong>2.0.6</strong> — WMS transparency works on Leaflet.</li>
<li><strong>2.0.5</strong> — the map stays usable when BeNomad Tiles is down.</li>
<li><strong>2.0.4</strong> — the default marker works, a geoserver with no vector map stays empty, and trace route is fixed.</li>
<li><strong>2.0.3</strong> — OpenLayers 10 compatibility and cross-engine fixes.</li>
<li><strong>2.0.2</strong> — keep your BeMap credentials out of the browser.</li>
<li><strong>2.0.1</strong> — maps pick up new map data on their own.</li>
<li><strong>2.0.0</strong> — the v2 release: modern JavaScript, vector maps, 3D, and every service in one library.</li>
</ul>

---

## 2.0.6 — November 2026

### WMS transparency works on Leaflet

On a `bemap.LeafletMap`, a `bemap.BemapLayer` or `bemap.WmsLayer` created with `transparent: true` sent `transparent=false&TRANSPARENT=true`, and BeMap read the first value, so the layer was requested opaque. It now sends a single `transparent` parameter with the layer's value. OpenLayers and MapLibre already did.

- A layer now also accepts the WMS spelling `TRANSPARENT: true`, on every engine.
- No other change. Upgrading is a drop-in bundle swap.

---

## 2.0.5 — November 2026

### The map stays usable when BeNomad Tiles is down

If BeNomad Tiles cannot be reached, a `bemap.MapLibreMap` with `tilesHost` no longer stays blank. It shows the BeMap WMS background under your overlays, and goes back to the vector tiles by itself when they answer again. No page reload.

```js
map.on('tiles:fallback', function (e) { /* e.wms is false when no WMS could be shown */ });
map.on('tiles:restored', function () { /* vector tiles are back */ });
```

The map switches when the tiles login or the first archive read gets no answer within `tilesFallbackDelayMs` (default 5000), when it fails with a network error or an HTTP 5xx (Cloudflare 520 to 526 included), or when 5 tile requests in a row fail. It never switches on 401, 403 or 429, and not when the browser is offline. The library retries after 10 s, then 20 s, 40 s… up to 5 min.

- Two new Context options: `tilesFallbackToWms` (default `true`; `false` keeps the 2.0.4 behaviour) and `tilesFallbackDelayMs`. They are not `tilesFallbackToDefault`.
- The WMS needs a `login` and `password`, or a `proxy`. With neither, you only get the event, with `wms: false`.
- Leaflet and OpenLayers maps already use the WMS: they are not affected.

See [Troubleshooting](index.html#subpage-jsapi_2_0_0-js-tiles-troubleshooting.md).

### Also fixed

- The `login` and `password` are now URL-encoded in service and WMS URLs. A password holding `&`, `<`, `|`, `{`, `+` or `%` broke the URL and BeMap answered 400.

### Also changed

- The library is delivered on [GitHub](https://github.com/BeNomadSAS/bemap-js-api) only. There is no zip on this portal any more.

---

## 2.0.4 — September 2026

A drop-in bundle swap: no breaking change.

- **The default marker renders.** `new bemap.Icon()` with no `src` pointed at a dead third-party URL, so the marker never appeared, and every clustered map without an icon was hit. The default is now an inline SVG pin.
- **`switchBackgroundLayer` works on MapLibre.** It was a stub. It now re-points the map to the new geoserver's archive and keeps your overlays. On Leaflet and OpenLayers, an unnamed layer no longer leaves the switch half-applied.
- **A geoserver with no vector map shows an empty basemap**, not another provider's data. Set `tilesFallbackToDefault: true` on the Context to get the old behaviour back.
- **Leaflet no longer stays grey when the Context has no `geoserver`.** The parameter is left out of the URL and the server uses the account's default.
- **Trace route.** `computeRnc` returns BeMap's answer as it is. `routingCriterias` are no longer sent. `TraceRouteOptions.EVT_OBJECTID_BASE64` is gone (the service refused it). `traceRouteQuality.score` reads the real distances.
- **`EvVehicles.toRoutingProfile()`** now sends the vehicle height, width, length and weights, which were dropped before.
- The text the library gives to AI assistants (`llms.txt`) and the tiles integration guide were corrected.

---

## 2.0.3 — August 2026

### OpenLayers 10 compatibility

A bug-fix release. No API addition, removal or rename: upgrading is a drop-in bundle swap. If you use **OpenLayers 10**, it is not optional: two features were broken.

- `bemap.Circle.setRadius()` crashed on OpenLayers 10, and WMS click-to-query (`onGetFeatureInfo`) did nothing. Both work now.
- Creating a `bemap.LeafletMap` no longer rewrites the shared `bemap.Map.EventType` values for the other maps on the page.
- Leaflet popups: they respect `visible: false`, can be closed with `show()` / `hide()`, and `clearPopup()` no longer leaks.
- Leaflet polygon edits and drags are no longer overwritten by the old coordinates.
- On MapLibre, `clearPopup()` only removes the map's own popups, not those of other maps or of your page.
- `bemap.Color` no longer produces an invalid colour from a negative channel.
- Drag events report the real start coordinate on OpenLayers.
- A method an engine does not implement now logs one warning and does nothing, instead of throwing.

---

## 2.0.2 — August 2026

### Your credentials never have to reach the browser

Until now, using the API from a web page meant putting a login and password into JavaScript, where anyone can read them in the browser's developer tools. Fine for a prototype, not for production.

You can now point the library at **your own server** instead. Your server holds the credentials and forwards the request; the browser never sees them.

```js
var ctx = new bemap.Context({
    proxy: 'my-server.example.com'   // no login, no password
});
```

The guarantee is absolute: with `proxy` set, **no BeMap credential is sent anywhere** — even if a login and password are also configured by mistake. Maps, search, routing and EV services all work through it, and map tiles still come straight from BeNomad, so you pay no extra bandwidth and add no latency.

Optionally add `bemapEnv` to tell your server which environment to use, so one deployment can serve test and production.

### Also fixed

- Map background images no longer occasionally request a malformed URL when no credentials are configured.

---

## 2.0.1 — July 2026

### Maps refresh themselves when we publish new data

When BeNomad republished a map, browsers could keep showing the old one — sometimes a blank map — until the user manually cleared their cache. Not something you could fix from your application.

Now every map carries a version stamp. A republished map is a new address as far as the browser is concerned, so it is picked up automatically, with no page reload and nothing for you to do. Where a version stamp isn't available, the library detects the change itself and repairs the view.

Map data still caches aggressively, so this costs nothing in speed.

### Also fixed

- Accounts limited to image-based map servers can now display the base map correctly.

---

## 2.0.0 — May 2026

The v2 release. Modern JavaScript, a new map engine, and every BeMap service available from one library.

### Modern, predictable JavaScript

Every service returns a **Promise**, so calls fit naturally into `async`/`await` and modern frameworks. No callbacks, no raw XHR, no hand-parsing JSON.

```js
var route = await routing.calculate(request);
```

Every service also supports **cancellation** — abandon an in-flight request when the user pans the map or types a new query, instead of waiting for a result you no longer want. And every failure arrives as a **typed error** you can branch on, rather than a string you have to match:

```js
if (err.getCode() === bemap.Error.ROUTING_NO_ROUTE) showNoRouteMessage();
```

There are 22 error codes covering routing, search, electric mobility and mapping. See [Error codes](index.html#subpage-jsapi_2_0_0-glossary-error-codes.md).

### Vector maps, 3D and a globe

A new map engine renders **vector maps on the GPU**: sharp at any zoom, on any screen, and far lighter over the network than image tiles. It brings 3D buildings, 3D terrain and a true globe view, and it reads BeNomad's own map data. <span data-right="ROLE_MAPPING and ROLE_MAPPING_MPTILES">See <a href="index.html#subpage-jsapi_2_0_0-js-tiles-overview.md">BeNomad Tiles</a>.</span>

Map styling now lives on the server. Update the look of your maps centrally and **every application picks it up — no redeploy, no new release**. Labels can switch language at runtime.

### Maps that load fast and stay loaded

Map data is delivered in a form the browser caches natively, so a returning visitor loads the map largely from cache — with nothing to install or configure. On a flaky connection the library retries intelligently and repairs tiles that fail, instead of leaving grey squares on the map.

### Every service in one library

Routing, matrix and isochrone calculations. GPS trace matching. Address search, autocomplete and reverse geocoding. Points of interest. Charging-station search, EV journey planning, charging-time estimates, the vehicle catalogue and reachable-area polygons. Plus account and server information.

For electric mobility, journey planning moved to the newer service version, adding toll costs, a printable route sheet and a detailed timeline of the journey — with no change to the code you write.

### Choose your renderer

Three map engines from the same code: **Leaflet**, **OpenLayers** and the new vector engine. Switch by changing one line. OpenLayers was upgraded from the 2017 release to the current one, and applications built on v1 continue to work unchanged.

### Attribution, done for you

A single attribution widget works across all three engines and keeps your map legally compliant without hand-assembling notices.

---

## Upgrading

Applications written against v1 keep working — v1 classes remain available throughout the 2.x line and are scheduled for removal in 3.0. Start with the [v1 → v2 cheat sheet](index.html#subpage-jsapi_2_0_0-migration-from-v1.md), or move service by service.

<p data-right="ROLE_MAPPING and ROLE_MAPPING_MPTILES">Coming from image-based map layers, see <a href="index.html#subpage-jsapi_2_0_0-js-tiles-overview.md">WMS → BeNomad Tiles</a>.</p>

<div class="bemap-callout">
<strong>Looking for the engineering detail?</strong> Commit-level release notes — every fix, option and internal change — live with the library source on <a href="https://github.com/BeNomadSAS/bemap-js-api" target="_blank">GitHub</a>.
</div>
