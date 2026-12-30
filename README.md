# parks-transit-etl-map
• Interactive map that fetches, filters, and plots neighborhood parks and transit stops in the browser
Interactive map that fetches, filters, and plots neighborhood parks and transit stops in the browser Parks & Transit ETL & Map
A lightweight web project that pulls public parks and transit stop data from open GeoJSON feeds, cleans the records in the browser, and plots them on an interactive map.
What It Does
• Extract: Fetches public park boundary and transit stop summary feeds directly in the browser with no API key or backend server. • Transform: Filters out closed or non-public sites, drops records with missing names or invalid coordinates, removes duplicate stop IDs, and flips GeoJSON's [longitude, latitude] order into [latitude, longitude] for mapping. • Load: Plots shaded park polygons and point markers colored by transit mode (bus, subway, rail) and tracks Raw, Loaded, and Dropped counts to surface data-quality filtering.
Design Trade-Off
Running the ETL pipeline client-side keeps hosting free and setup simple via GitHub Pages, at the cost of not storing historical schedule snapshots unless paired with a scheduled workflow later.
Status
Repository and GitHub Pages deployment are configured under janah-source/parks-transit-etl-map. Final map file upload is queued for desktop polish.
