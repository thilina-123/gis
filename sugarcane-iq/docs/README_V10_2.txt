Sugarcane IQ V10.2 – Second Workspace GIS & Land Digitizing

This package is based on the V10.1 Second Workspace GIS build.

Updates:
1. The second workspace GIS map displays a capped sample of 100 existing sugarcane plot polygons from the supplied GeoJSON source, rather than loading all 7,330 polygons into this workspace.
2. Map filters: All movements, Newly Added, Removed, and Existing Sample.
3. Clicking a sample parcel opens a farmer/land information popup with plot reference, farmer name, GND, Field Officer, approximate acreage and a Google Maps navigation link.
4. Street and satellite basemaps remain available.
5. Digitize new land: click the map to create polygon vertices, finish the polygon, and calculate acreage automatically using a spherical area approximation.
6. Save the land movement record with its digitized polygon geometry in the current browser session.
7. Export saved digitized land polygons as KML or zipped ESRI Shapefile (SHP). SHP export uses the shp-write browser library loaded from a CDN and requires internet access.
8. Three workspace cards use a consistent green palette with three distinct green shades.

Important:
- The 100 existing plots are a demonstration sample selected from the supplied 7,330-feature source GeoJSON. They are not the complete land inventory.
- Farmer and plot attributes shown in the map popup come from the supplied GeoJSON properties. Some farmer-to-plot links in the demo source are synthetic/spatial-only; verify against official records before operational use.
- Newly digitized records are stored in the current browser session only. They are not persisted to a server/database and will not automatically appear in the main Land Monitoring workspace.
- SHP/KML export includes polygons digitized and saved in this second workspace session. Exporting SHP creates a ZIP containing the shapefile components.
- Google Maps navigation opens an external Google Maps direction URL using the parcel centroid.
- Satellite and Street tiles and the SHP export library require internet access.
- Demo login: username 0 / password 0. This is client-side demonstration access, not production security.
