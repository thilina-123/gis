Sugarcane IQ V10.7 – Second Workspace GIS / 60:40 Land Movement / Digitizing Fix

Scope:
- Built from the supplied SugarcaneIQ_V10_6.zip.
- Changes are limited to the second workspace (New & Removed Cultivation Lands) and its map/table/digitizing functions.
- The primary Land Monitoring workspace data and modules are left unchanged.

Implemented:
1. The second workspace now selects exactly 100 polygons from the existing 7,330-feature GIS GeoJSON source.
2. Exactly 60 of those 100 are classified as “Newly Added” and 40 as “Removed” for demonstration purposes.
3. Map symbology: newly added polygons are harvest-gold; removed polygons are red.
4. The table is rebuilt from the same 100 polygon features, with the actual source geometry stored on every row. Table row and “Zoom to plot” button both fly to the exact matching polygon, highlight it, and open the farmer/land profile.
5. Table filter and map filter are synchronized: All, Newly Added, Removed, Existing Sample.
6. Digitizing was rebuilt: start drawing, click map points (including clicks on existing polygons), undo vertices, finish polygon, calculate area in acres, save geometry to the land record, and display newly digitized polygons on the map. Drawing mode changes cursor and map status.
7. KML and SHP export functions continue to export records with saved polygon geometry.

Data caveat:
- The 60/40 split is a synthetic demonstration classification, not a verified historical land change. Real land change requires validated before/after cultivation records or field verification.
- Existing source GIS geometries are genuine source geometry; farmer/harvest/revenue details remain demo/synthetic where not present in verified source records.
- New digitized records are session-only in this demo and are not persisted to a server/database.

Validation:
- 3 inline JavaScript blocks passed Node syntax checking.
- Source GeoJSON contains 7,330 features; the deterministic sampling rule returns exactly 100.
- ZIP archive integrity test passed.
- Full browser end-to-end testing was not performed in this environment.
