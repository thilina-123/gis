Sugarcane IQ V10.3 – Table-to-Map Focus, Workspace Switch, Live Geometry Measurement

Updates:
1. Land movement register rows are clickable. Selecting a row zooms to its saved digitized geometry or coordinates and opens an animated information popup with a Google Maps navigation link.
2. Where a demo record has no exact plot geometry or coordinates, the map locates a sample plot in the same GND when available. The popup explicitly states this is only a GND-level sample reference and the exact plot link is unverified. Digitizing and saving the actual parcel geometry enables exact zoom.
3. Added a persistent floating “Switch Workspace” button while inside Land Monitoring, so the user can return to the three-workspace selector.
4. Digitizing now supports Polygon / Land Area and Line / Length modes.
5. Measurements update live as vertices are added or undone:
   - Polygon: area in acres and perimeter in metres.
   - Line: length in metres.
6. Measurement labels are displayed on the drawing while digitizing and remain attached to saved geometries on the map.
7. KML export now supports both Polygon and LineString geometry.
8. SHP export includes separate polygon and line layers in the shapefile ZIP package.

Measurement method:
- Length uses a haversine/geodesic segment calculation on a spherical Earth approximation.
- Polygon area uses a spherical geographic-coordinate area approximation and is converted to acres.
- For survey-grade/legal area and length, use a projected CRS suitable for the project (e.g. an appropriate UTM zone) and verify with official survey coordinates.

Important:
- Existing sample plots in the second workspace are capped at approximately 100 from the source GeoJSON.
- Demo land movement rows without a recorded geometry/coordinate are not exact plot matches. The GND fallback is only a visual reference and is labelled as such.
- Newly digitized records remain in the current browser session only and are not persisted to a server/database or automatically merged into the primary Land Monitoring workspace.
- SHP export relies on the shp-write browser library loaded from a CDN and requires internet access.
- Demo login: username 0 / password 0. Client-side demonstration only, not production security.
