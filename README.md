# U.S. Coal Power and Its CO₂, 1950–2040

**Live map:** https://drake1994.github.io/us-coal-timeline/
(add `?co2=1` to open with the CO₂ layer on)

An interactive map of every U.S. coal generating unit: when it came online, when it stopped burning coal (retired or converted to gas), what its owner has announced, and how much CO₂ each plant has put out since 1995.

**The headline:** U.S. coal plants put out about **762 million metric tons of CO₂ in 2025**, about as much as 166 million cars. Only about **26%** of that is scheduled to stop by 2040 under owners' announced plans. The other **74%** comes from coal units with no retirement date.

## What you can do with it

- **Move through time** with the slider or Play (1950–2040). Plants appear when their first unit comes online; they turn into hollow rings when they stop burning coal (gray = retired, aqua = converted to gas).
- **Color = retirement status:** no retirement date, announced retirement, converted to gas, retired.
- **Show CO₂:** shaded halos under each plant, sized by that year's CO₂. Measured 1995–2025; dashed and lighter from 2026 on, when the numbers are projected.
- **Filter by grid region or state.** The headline, numbers and charts all update (for example: in ERCOT, only about 4% of coal CO₂ is scheduled to stop by 2040).
- **Click any plant** for its owner, grid region, CO₂ that year and every unit.

## Key numbers

| | |
|---|---|
| Coal CO₂, 2025 (EPA, plants on map) | ~762 million metric tons |
| Coal power CO₂ peak (EIA national) | ~2.0 billion metric tons (2007) |
| Coal power CO₂, 1973 vs 2025 (EIA national) | 824 vs 751 million metric tons |
| Share scheduled to stop by 2040 | ~26% |
| Peak coal capacity | ~343 GW (2011) |
| Burning coal at end of 2025 | ~190 GW |
| No announced retirement date | ~135 GW |

## Data and method

- **Plants and capacity:** U.S. EIA, Form EIA-860M, October 2026 (Operating and Retired tabs, coal technologies), nameplate MW at the end of each year.
- **Converted plants:** when a coal unit is converted to gas, EIA relists it as a gas unit, so it drops out of a coal filter. 157 such units (83 plants, ~33 GW) were added back using EPA's emissions records. A converted unit counts as coal until the last year EPA recorded coal as its main fuel.
- **CO₂:** U.S. EPA Clean Air Markets Program Data (CAMPD), annual emissions by unit, 1995–2025, coal-burning years only, converted from short tons to metric tons. Units were matched to EIA generators with EPA's public [EPA–EIA crosswalk](https://github.com/USEPA/camd-eia-crosswalk), then by unit number.
- **Missing CO₂:** for unit-years that reported fuel burned but not CO₂ (about 4%), CO₂ is calculated from fuel burned and the unit's own emission rate. These are flagged in the data.
- **Projection (2026–2040):** each unit keeps its 2025 CO₂ until its announced retirement; units with no date keep running. This is "if announced plans happen," not a forecast.
- **National CO₂ line (chart, 1950–2025):** U.S. EIA estimates of CO₂ from coal at power plants, calculated from fuel burned. Monthly Energy Review Table 11.6 (1973–2025) and Annual Energy Review 2011 Table 11.2e (selected years 1949–1970). Plants did not measure CO₂ at the stack before EPA's Acid Rain Program began in 1995, so there is no plant-level CO₂ before then.
- **Plant CO₂ before 1995 (estimated):** each plant at the CO₂ per MW EPA measured for it in 1995–97, applied to the coal units it had running that year, scaled down each year so the total never exceeds EIA's national figure. Drawn lighter on the map and labeled "estimated." Plants with no 1995–97 EPA data get no estimate.
- **Cars:** EPA's figure of about 4.6 metric tons of CO₂ per typical passenger vehicle per year.
- **Grid region:** EIA balancing authority code. The seven ISO/RTO markets by name; other areas grouped as *Non-market East* or *Non-market West*.

## Caveats

- **Before 2002, capacity is incomplete:** EIA's retired list starts in 2002.
- **The projection could run high** (plants often run less before closing) **or low** (retirements keep getting delayed, as with the 2025 federal orders).
- **Dual-fuel plants:** a few plants EIA now lists as gas still burned some coal in 2025 (for example Belews Creek and Cliffside in North Carolina). They are counted as converted, so their coal CO₂ stops after 2025.
- EPA covers fossil units over 25 MW; very small industrial coal boilers have no CO₂ data. About 0.15% of coal CO₂ since 1995 could not be tied to a plant on the map.
- Puerto Rico and one 1.5 MW plant with no location are excluded.

## Built with

- [Leaflet](https://leafletjs.com/) for the map and [Chart.js](https://www.chartjs.org/) for the charts
- Basemap: [OpenFreeMap](https://openfreemap.org/) (© [OpenMapTiles](https://www.openmaptiles.org/), data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors)
- Imagery: USDA / [USGS The National Map](https://www.usgs.gov/programs/national-geospatial-program/national-map) (public domain)

## Files

```
index.html                 the map and dashboard (one page, no build step)
data/coal_units.geojson    one point per coal generating unit (incl. converted units)
data/coal_emissions.json   CO₂ per plant per year, metric tons, by retirement status
data/coal_co2_national.json  EIA national coal power CO₂, 1949–2025
```
