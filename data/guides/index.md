# Documentation

<p>The docs on this page contain instructions on how to get started with each product.

You may also want to:
- Understand basic map concepts
- Explore examples



## Services


<div class="index-cards">
<div class="index-group index-card">
	<h4>Routing</h4>
	<div>
		<p>
			<span class="fas fa-lg fa-route index-icon float-right"></span>
			This documentation sets out the uses of BeNomad Routing services. It performs several computations based on the road network. With this service, you can perform:
			<ul>
				<li>Route calculation: Calculate optimal routes and ETAs for specific transportation modes (car, EV, bus, truck, taxi, pedestrian…) with different optimization criteria (tolls, highway, waypoints…).</li>
				<li>Isochrones: Show users how far they can go within a specified amount of time, distance, or energy.</li>
				<li>Origin destination matrix calculations: Calculate routes, distances, and ETAs between multiple origins and destinations in a simple and easy way.</li>
				<li>TraceRoute: Compute the most probable driving route from a GPS trace. Automatic correction of GPS measurements creates a clean route to be displayed on a map or used for other analysis.</li>
			</ul> 
		<span class="index-links">
			<a href="index.html#page-index-routing.md">See more details</a>
			<span><a href="index.html#subpage-rest_1_0_0-examples-routing-service-v1_0_0.md">Playground</a> · <a href="index.html#subpage-rest_1_0_0-tutorials-routing-service-v1_0_0-introduction.md">Tutorials</a> · <a href="index.html#subpage-rest_1_0_0-routing-service.md">API reference</a></span>
		</span>
	</div>
</div>
<div class="index-group index-card">
	<h4>Electric Mobility</h4>
	<div>
		<p>
			<span class="fas fa-lg fa-charging-station index-icon float-right"></span>
			Improve EV driving experience with dedicated features like EV routing, charging station search, reachable areas, an EV database, and real-time car data.<br/>
			<ul> 
				<li>Assist users in locating charging stations, providing charging duration and cost information.</li>
				<li>Display the reachable area: Line connecting points representing the reachability without charging around a given start point.</li>
				<li>Find or display charging stations around an address, including real-time availability, pricing, or network information.</li> 
				<li>Estimate the charging duration using our precise charging curve algorithms.</li>
				<li>Provide an approximate cost based on the required charge and price list.</li>
				<li>Access an extensive Electric Vehicles database, including images, WLTP information, battery capacity, charging speed.</li>
			</ul> 
		<span class="index-links">
			<a href="index.html#page-index-electric-mobility.md">See more details</a>
			<span><a href="index.html#subpage-rest_2_0_0-examples-evsmartrouting-service-v2_0_0.md">Playground</a> · <a href="index.html#subpage-rest_2_0_0-tutorials-evtrip-first_trip-service-v2_0_0.md">Tutorials</a> · <a href="index.html#subpage-rest_2_0_0-evsmartrouting-service-v2_0_0.md">API reference</a></span>
		</span>
	</div>
</div>
<div class="index-group index-card">
	<h4>Search</h4>
	<div>
		<p>
			<span class="fas fa-lg fa-map-marker-alt index-icon float-right"></span>
			Allow searching for information and data from the map: addresses, coordinates, POIs, map attributes, and geofences.
			<ul>
				<li>Convert a readable address into geographic coordinates. Could be used to display a location on a map. Available in Batch for large amounts of data.</li>
				<li>Convert geographic coordinates (latitude and longitude) into readable addresses. Available in Batch for a large amount of data.</li>
				<li>Provide the user with all the necessary information from the map. For example, it can be used to show traffic signs or road junctions in a geographical area.</li>
				<li>Set up a geographic polygon to track if an asset is within or outside the defined area.</li>
				<li>Find POIs (restaurants, hotels, etc.) around a location. Results can be limited by the walking/driving distance to reach the POI.</li>
			</ul>
		<span class="index-links">
			<a href="index.html#page-index-search.md">See more details</a>
			<span><a href="index.html#subpage-rest_1_0_0-examples-geocoding-service-v1_0_0.md">Playground</a> · <a href="index.html#subpage-rest_1_0_0-tutorials-geocoding-service-v1_0_0-parameters.md">Tutorials</a> · <a href="index.html#subpage-rest_1_0_0-geocoding-service.md">API reference</a></span>
		</span>
	</div>
</div>
<div class="index-group index-card">
	<h4>Mapping</h4>
	<div>
		<p>
			<span class="fas fa-lg fa-map index-icon float-right"></span>
			Improve your solutions with customized mapping services (tiles, images, and information) available worldwide.
		</p>
		<span class="index-links">
			<a href="index.html#page-index-mapping.md">See more details</a>
			<span><a href="index.html#page-examples-mapping-display-bemap-api.md">Playground</a> · <a href="index.html#page-tutorials-mapping-wms-1_3_0-satellite.md">Tutorials</a> · <a href="index.html#page-mapping-wms-1-3-0-getmap.md">API reference</a></span>
		</span>
	</div>
</div>
<div class="index-group index-card">
	<h4>More services</h4>
	<div>
		<p>
			<span class="fas fa-lg fa-th-large index-icon float-right"></span>
			Add live and reference data to your solutions.
			<ul>
				<li>Traffic: Get real-time traffic events and OpenLR decoding.</li>
				<li>Weather: Get current weather and forecasts for a location.</li>
				<li>Currency: Get exchange rates and convert amounts between currencies.</li>
				<li>Feature of land: Get the map features around a location.</li>
			</ul>
		<span class="index-links">
			<span><a href="index.html#subpage-rest_1_0_0-examples-weather-service-v1_0_0.md">Playground</a> · <a href="index.html#subpage-rest_1_0_0-traffic-service.md">API reference</a></span>
		</span>
	</div>
</div>
</div>

<div class="index-footer">
	<h2>BeNomad</h2>
	&copy; <a href="https://benomad.com/" target="black">BeNomad</a> 2002-<span class="js-date-year"></span>,
	we have been designing, developing and marketing mapping and navigation software tailored to helping companies manage their mobile resources as effectively as possible.
	<span class="glyphicon glyphicon-earphone"></span> +33 (0)493 730 496
</div>