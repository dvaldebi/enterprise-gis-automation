# Automated Road Attribution

Python workflow for matching infrastructure assets to authoritative roads using ArcGIS API for Python, Shapely and PyProj.

## Method
- Preserve populated fields.
- Match existing road identifiers or use nearest-road analysis in a metric CRS.
- Reject matches beyond 30 m and competing road IDs within 3 m of the best distance.
- Report exceptions and batch updates.

## Setup
Use authorized demonstration services, configure the GIS connection and service URLs, and keep dry-run enabled until reviewed. Requires arcgis, shapely and pyproj. The demonstration has not been executed against live services.
