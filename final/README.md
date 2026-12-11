# Building Near the Train: Where Seattle's New Housing Meets Light Rail

**Aaron Jacowitz · GEOG 458 Final Project · December 2026**

**Live map:** https://aaronsj-uw.github.io/geog458-labs/final/
**Repository:** https://github.com/aaronsj-uw/geog458-labs/tree/main/final

![Overview of the map](images/overview.jpg)

## Main intention

Seattle is betting that new housing will follow light rail. The One Seattle Plan, adopted in December 2025, directs growth toward centers near transit. Sound Transit opened Judkins Park in March 2026 and Pinehurst in September 2026, and more stations are planned for Ballard and West Seattle. My project asks a simple question: **was new housing actually being built near light rail before the new plan took effect, or was transit-oriented growth mostly on paper?**

The map shows every new residential building permit issued in Seattle from 2015 to 2025, sized by housing units added, along with half-mile walk zones around all current and planned Link stations in the city. The main finding is that **56% of the 91,688 units permitted in that period were within a half mile of a current or planned station, on about 21% of the city's area.** Growth concentrated near rail, but unevenly. Downtown, South Lake Union and Capitol Hill station areas absorbed most of it, while the Rainier Valley stations (open since 2009) averaged 2.6 units per acre, compared with 4.8 for the city's other stations open by 2021.

## Target audience

Seattle residents, renters and students who hear a lot about upzoning and light rail but rarely see the two compared on one map. A second audience is people in planning and real estate, such as neighborhood groups, reporters and developers, who want a quick visual answer to where growth is and is not happening around transit.

## Design sketch

The layout has two parts. A scrolling side panel on the left holds the title, author, description, a headline statistic, five story steps, two linked charts, and the layer controls. The map fills the rest of the screen, with the legend in the lower right and a supplementary map in the lower left.

```
+--------------------+-----------------------------------------------+
| Title, author      |                                   [+][-][⛶]   |
| Description        |                                               |
| [ 56% headline ]   |          Main map: permits + walk zones       |
| (1)(2)(3)(4)(5)    |                                               |
| Story text         |                                               |
| [Units by year  ]  |  +--------------+                 +--------+  |
| [play, slider   ]  |  | Supplementary|                 | Legend |  |
| [Station ranking]  |  | map: 2044    |                 |        |  |
| Layer toggles      |  | centers      |                 |        |  |
| About the data     |  +--------------+                 +--------+  |
+--------------------+-----------------------------------------------+
```

Visual variables follow the level of measurement:

- **Units per permit (ratio):** proportional circles, with circle area scaled to units (square root of the radius). The scale is fixed across years, so years can be compared.
- **Housing type (nominal):** hue. Purple marks large multifamily buildings, orange marks middle housing, green marks other multifamily, and gray marks unclassified permits.
- **Units per acre in each walk zone (ratio, normalized by area):** a five-class sequential blue ramp, with quintile breaks.
- **Station status (nominal):** point color. Dark stations are the original 2009 line, teal stations opened 2016 to 2021, gold stations opened in 2026, and hollow points are planned ST3 stations.

The basemap is Mapbox Light so the data stands out. The map uses the Web Mercator projection with an imperial scale bar, which suits a city-scale web map where distortion is negligible.

## Data

| Dataset | Source | Format | Use |
|---|---|---|---|
| Building Permits (ID 76t5-zqzr) | City of Seattle Open Data (data.seattle.gov), Socrata API | JSON points (lat/lon) | New residential permits 2015 to 2025, HousingUnitsAdded, housing category, status |
| Sound Transit Link stations | Seattle GeoData (ArcGIS REST) | Points, stored in the HTML file | 30 current and planned stations inside Seattle |
| Link light rail alignment (simplified) | Seattle GeoData (ArcGIS REST) | GeoJSON lines | Lines in service |
| Centers Boundaries 2044 | Seattle GeoData (ArcGIS REST) | GeoJSON polygons | One Seattle Plan growth centers (supplementary map) |
| Centers and Corridors rezone area | Seattle GeoData (ArcGIS REST) | GeoJSON polygons | Phase 2 rezone area (supplementary map) |

Permit filter: `permittypedesc = 'New'`, `housingunitsadded > 0`, issued 2015 to 2025, status Issued, Completed, Inspections Completed, Approved to Occupy or Phase Issued. After removing exact duplicates, this gives 9,869 permits. All layers are requested in WGS 84 (EPSG:4326).

## Workflow

1. **Explore and filter permits** with Socrata queries to choose the fields and statuses that count as real new housing.
2. **Build the station list.** I took station locations from the City's Sound Transit layer and updated their status by hand. The layer still listed Pinehurst as "In Construction," but it opened September 30, 2026, and Judkins Park opened March 28, 2026.
3. **Load data live in the browser.** The page requests permits from the Socrata API and planning layers from ArcGIS REST, then caches permits in localStorage so reloads are fast.
4. **Spatial analysis with Turf.js.** I drew a 0.5-mile circle around each station and split overlapping circles with a Voronoi diagram. Each permit is assigned to its nearest station if it falls within half a mile. This keeps any unit from being counted twice.
5. **Summarize.** I computed units, permits and units per acre for each station area by year, and grouped areas by status (open by 2021, opened 2026, planned, rest of city).
6. **Visualize** with Mapbox GL JS (map and supplementary map), D3 (two linked charts) and a five-step story whose text is generated from the computed numbers.

## Interactivity and features

- **Events:** hovering a permit shows its unit count, and clicking opens a popup with the address, year, type, status and a link to the City permit record. Hovering a walk zone highlights it, and clicking one selects it. The map also supports zoom, pan and rotate.
- **Map, chart and text linking:** clicking a walk zone (or a bar in the ranking chart) zooms the map to the station. The year chart then switches to that station's trend, the ranking highlights it, and a text card summarizes it. Clicking a year bar, using the slider, or pressing play filters the permits on the map by year. Clicking a legend category hides or shows that housing type.
- **Mapbox GL JS features beyond the labs:** feature-state for hover and selection highlighting, a fill-extrusion 3D view that raises each walk zone by its units per acre, a second synchronized map, `circle-sort-key` so small permits draw above large ones, zoom-interpolated styling, and in-browser geoprocessing with Turf.js (circle, Voronoi, intersect, distance).

![Station detail view](images/station-detail.jpg)
![3D view of units per acre](images/3d-view.jpg)

## Findings

- **56%** of new units (2015 to 2025) were within a half mile of a current or planned station.
- The share near stations **fell from 63% (2015 to 2019) to 51% (2021 to 2025).** Large apartment buildings stayed concentrated near rail (72% of their units, then 64%), but townhouses and other middle housing spread across the city, with only 26% of their units near stations.
- **Denny, a station that is only planned, has the highest density** (42.5 units per acre), and planned ST3 station areas received 24,133 units. In some places growth is ahead of the trains.
- Around U District, Roosevelt and Northgate (opened October 2021), permitting averaged 778 units a year in 2015 to 2020 and 628 a year in 2021 to 2025. Most building came **before** opening, and permitting slowed citywide after 2021.
- Stadium, SODO and UW station areas got almost no housing because their land is stadiums, industry and campus. Pinehurst received only 77 units, which is the context for the new Pinehurst-Haller Lake Urban Center.

## Hardships and troubleshooting

- **Heatmap feedback.** My proposal planned a heatmap with a time slider. The instructor pointed out that a heatmap shows relative density, which rescales and misleads when comparing years. I replaced it with fixed-scale proportional circles and with walk zones normalized to units per acre, so every year and every station uses the same scale.
- **The official walkshed layer did not fit.** The City's half-mile major transit walkshed layer comes dissolved into a few polygons and includes bus rapid transit stops, so I could not get statistics for each station from it. I built station-level walk zones myself with Turf.js circles and used a Voronoi split to stop overlapping downtown zones from counting the same unit twice.
- **Outdated station status.** The public station layer still marked Pinehurst and other stations as under construction, so I curated a station file with verified opening dates.
- **Heavy layers.** The full zoning layer was too large to load in the browser. I used the Centers Boundaries 2044 and Phase 2 rezone layers on the supplementary map instead, simplified with `maxAllowableOffset`.

## Limitations

Walk zones are straight-line half-mile circles, not street-network walksheds, and their acreage includes some water along the shoreline, so the 21% area share is approximate. Permits are not completed buildings: some issued permits may never be built. Housing categories come from the City's dataset, and about 6% of units are unclassified.

## Reflection

The most useful part of this project was letting the data change my story. I expected the newest stations to show a clear jump in housing after opening. Instead, the north-line data showed developers building ahead of the trains, and the densest station area is one that does not exist yet. The instructor's comment about heatmaps also changed how I think about time-series maps. A layer can look convincing and still mislead if its scale changes between frames. If I continued the project, I would replace the circles with real street-network walksheds, add the Zoned Development Capacity layer to show unused capacity around each station, and compare permits with completed units.
