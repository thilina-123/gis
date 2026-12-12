Sugarcane IQ V10.8 – Digitizing PDF Map Layout Export

Scope:
- One addition only: an "Export PDF Map Layout" button in the second workspace (New & Removed Cultivation Lands), next to Export KML / Export SHP.
- No existing interface, data, function or calculation was changed. The patch only adds the button and one new script block.

How to use:
1. Open workspace 2, digitize a land polygon (Digitize new land -> click points -> Finish polygon). Saving the record is optional.
2. Pan/zoom the map to the area you want printed. The layout uses the current map view and basemap (Satellite or Street).
3. Click "Export PDF Map Layout".

PDF contents (A4 landscape):
- Page 1: LAND DETAILS table under the map (ID, Plot ID, Farmer name, Field officer, GND, DSD, Acres, Hectares, Status, centre lat/lon). If a digitized land has no field officer or GND recorded, both are auto-filled from the GND boundary layer and the nearest existing GIS plot, and marked * (verify in the field). A plot selected from the table or map is also included (ID S1).
- Page 1 also: title block, map frame (basemap + plots + digitized parcels labelled D1, D2... with acreage), lat/long graticule (DMS), north arrow, scale bar and print scale, legend, digitized parcel summary, map information, Prepared/Checked/Signature block and disclaimer.
- Page 2+: parcel schedule table (reference, plot, farmer, GND, movement, date, acres, hectares) and boundary vertex coordinates (decimal degrees and DMS) for each digitized parcel.
- Includes the finished but unsaved polygon (marked "pending") plus every digitized record saved in this session.

Notes:
- Uses the jsPDF / autoTable libraries already loaded by the app (internet required).
- Basemap tiles are fetched at print resolution. If they cannot load (offline or blocked), the PDF still shows all vector layers and states how many tiles loaded.
- Area is a spherical approximation. It is not survey-grade.
- Validation: JavaScript syntax check passed, and a headless-browser run against mocked Leaflet/jsPDF ran without errors. A full end-to-end test with the real CDN libraries and live tiles was not possible in this environment.
