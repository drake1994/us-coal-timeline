U.S. Coal Power, 1950–2040

Live map: https://drake1994.github.io/us-coal-timeline/

An interactive map of every coal generating unit in the U.S. Energy Information Administration's (EIA) generator inventory: when it came online, when it retired, and when its owner plans to retire it. Press Play to watch U.S. coal capacity build out from the 1950s, peak around 2011, and decline through the retirements announced to date.

What you can do with it
Move through time with the slider or the Play button (1950–2040). Plants appear when their first unit comes online and shrink as units retire.
Color the map three ways:
Retirement status: no retirement date, announced retirement, or since retired
Decade built: how old the fleet is
Grid region: PJM, MISO, SPP, ERCOT and the other markets, plus utility-run areas outside them
Filter by grid region and/or state. All numbers and charts update.
Click any plant to see its owner, grid region and every unit, with capacity, online year and retirement year.
Key numbers (EIA inventory, October 2026)
	
Peak U.S. coal capacity	~312 GW (2011)
Operating at end of 2025	~182 GW
Announced retirements, 2026–2039	~47 GW
No announced retirement date	~135 GW (about three-quarters of today's fleet)
Data and method
Source: U.S. EIA, Preliminary Monthly Electric Generator Inventory (Form EIA-860M), October 2026. Operating and Retired tabs, filtered to coal technologies (conventional steam coal and coal IGCC).
Unit of analysis: individual generating units (1,353 units at 554 plants), grouped into plants for the map. Capacity is nameplate MW, counted at the end of each year.
Owner, sector and grid region were joined to each unit by plant ID + generator ID. Grid region is based on EIA's balancing authority code. The seven ISO/RTO markets are shown by name; other balancing areas are grouped as Non-market East or Non-market West.
Data prep: cleaned in Excel, converted to points in ArcGIS Pro (XY Table To Point), and exported as GeoJSON (data/coal_units.geojson).
Caveats
Before 2002 the numbers are incomplete. EIA's list of retired units starts in 2002, so earlier years only include units that were still operating in 2002 or later. Actual coal capacity in the 1950s–1990s was higher than shown.
2026 onward is based on announced plans, which have been changing. Units with no announced retirement date are assumed to keep running.
Puerto Rico and one 1.5 MW plant with no location are excluded.
Built with
Leaflet for the map and Chart.js for the charts
Basemap: OpenFreeMap (© OpenMapTiles, data © OpenStreetMap contributors)
Imagery: USDA / USGS The National Map (public domain)
Files
index.html               the map and dashboard (one page, no build step)
data/coal_units.geojson  one point per coal generating unit
