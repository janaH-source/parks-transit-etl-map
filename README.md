# Parks & Public Transit ETL Map

An interactive MapLibre GL JS map that requests selected OpenStreetMap features through the Overpass API and converts the returned elements into map-ready GeoJSON layers.

- **Live application:** https://janah-source.github.io/parks-transit-etl-map/
- **Portfolio:** https://janah-source.github.io/geospatial-etl-portfolio/

## Technologies
JavaScript (ES6+), MapLibre GL JS 4.7.1, Overpass API, OpenStreetMap data, OpenFreeMap Liberty style, GeoJSON, HTML, and CSS.

## Data workflow

### Extract
After the map style loads, the application sends an Overpass API query for:
- Park ways tagged `leisure=park`
- Bus-stop nodes tagged `highway=bus_stop`
- Railway-station nodes tagged `railway=station`

The query is centered on the configured Chicago coordinates and uses a 1,500-meter radius.

### Transform
The JavaScript iterates through the returned Overpass elements:
- Park ways with more than three geometry points are converted into GeoJSON Polygon features.
- Bus-stop and railway-station nodes are converted into GeoJSON Point features.
- The feature name is taken from the OpenStreetMap `name` tag, or set to `Unnamed` when no name is provided.

The current implementation does **not** perform duplicate-ID removal or closed/non-public site filtering. It also does not calculate Raw, Loaded, and Dropped counts; the status panel reports the number of features placed in each group.

### Load and interact
MapLibre GL JS displays separate parks, bus-stop, and rail-station layers. Checkboxes control layer visibility, and clicking a feature opens a popup with its name. The application displays loading, result-count, and request-error messages.

## Hosting
The application is published as a static site on GitHub Pages. The repository currently has no custom `.github/workflows` deployment file.

## Source
See [index.html](./index.html) for the complete implementation.
