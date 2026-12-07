# Charge Pass service
List of charge passes for a provider.

Charge passes can be used with the [Charging Stations](index.html#subpage-rest_1_0_0-examples-charging-station-service-v1_0_0.md) service (see the [API Charging Stations](index.html#subpage-rest_1_0_0-chargingstation-search-service.md))
and the [EV Smart Routing](index.html#subpage-rest_2_0_0-examples-evsmartrouting-service-v2_0_0.md) service (see the [API EV Smart Routing](index.html#subpage-rest_2_0_0-evsmartrouting-service-v2_0_0.md)).

## Sample
For more details, see the API documentation of [Charge Pass service](index.html#subpage-rest_1_0_0-chargingstation-chargepass-service.md).

<form class="form-horizontal" role="form">
  <div class="row form-group">
    <div class="col-md-12">
      <button type="button" class="btn btn-primary" id="run"><span></span> Get charge passes</button>
    </div>
  </div>
</form>

```
{"bemap":{"language":"javascript", "run":true,"hide":true, "src":"rest_1_0_0/examples-charging-chargepass-service-v1_0_0.js"}}
```

__Request__

<span id="requestComment"></span>
<div id="request" class="CodeMirror"></div>
<i>To change the parameter values, please, use selectors "Geo-server" and "Charging station" of the left menu.</i>

<p>&nbsp;</p>

__Response__

<span id="responseTime"></span>
<textarea id="response"></textarea>

See the [authentication page](index.html#page-authentication.md) for the login, password process.
