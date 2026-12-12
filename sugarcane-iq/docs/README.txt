SUGARCANE IQ V4 — GIS LINKAGE & FILTER CORRECTION

This build includes 7,330 source sugarcane plot polygons from the supplied jgg.shp layer.
GIS key: Plot_no. Farmer master crosswalk key: Spatial_Plot_No.
Unique farmer-master plot keys: 988; exact keys found in source GIS: 988.
The supplied farmer master contains 12 repeated Spatial_Plot_No values; duplicate keys are ambiguous and must be checked against the company master register. The first record for each duplicate key is used for the map-linked plot.

GND filtering uses the actual Survey_GND field from the supplied GIS layer. The CSV's previous synthetic GND grouping has been replaced in the joined monitoring dataset with Survey_GND. Field-officer assignment is retained for the supplied 1,000 farmer records; officer assignments for additional plots are synthetic demo assignments.

All 7,330 GIS polygons are included. Records that have no matching supplied farmer-master row are populated with synthetic demo monitoring attributes, based on source plot geometry/area and marked SPATIAL_ONLY_SYNTHETIC_DEMO. They are not verified farmer/policy records.

Google Maps navigation uses the supplied Latitude/Longitude attributes as destination coordinates. Check coordinates before operational dispatch.

The GND overlay is dissolved from plot polygons grouped by Survey_GND. It is NOT an official cadastral GND boundary layer. Satellite basemap requires internet access.

Generated AI risk, NDVI, rainfall, fertilizer-use, yield, harvest, delivery, incidents and additional synthetic records are demonstration-only. AI risk is rule-based and not a trained AI model. The profile image is illustrative, not a photograph of the selected plot.

Files:
- index.html: Leaflet web GIS app
- sugarcane_plots_linked_7330.geojson: all source plot geometries and plot identifiers
- gnd_layer_survey_gnd.geojson: dissolved Survey_GND overlay
- sugarcane_plot_attributes_7330.csv: joined + generated plot attributes
- uploaded_farmer_master_1000.csv: original supplied farmer master preserved
- sugarcane_field_profile_ai_demo.png: illustrative profile image

Run: open index.html in a modern browser with internet access.


V5 GND INTEGRATION
- Replaced the derived GND overlay with the GND polygon layer supplied in cnsumer(1).zip.
- Dissolved multipart pieces by DSD + GND to create 319 unique GND boundary features.
- Spatially assigned sugarcane plots to GND polygons using plot representative points in the source projected CRS.
- GND assignment coverage: 7232 of 7330 plots; 98 plots are outside / not covered by the supplied GND boundaries.
- Field Officer values are sourced from the supplied sugarcane plot shapefile FA_Name field (7329 matched plots).
- Map and register Field Officer dropdowns cascade from the selected GND.
- official_gnd_boundaries.geojson is the standalone GND boundary layer.


V6 PROFESSIONAL UI & DEMO LOGIN
Username: admin
Password: Sugarcane@123
The sign-in gate is client-side demonstration access only. Do not use real passwords or expose sensitive production data. For production, implement server-side authentication, password hashing, HTTPS, role-based access control and secure session handling.


V7 ENHANCEMENTS
- Animated full land profile modal transition.
- Per-plot cultivation history (5 simulated seasons).
- Farmer credit ledger: fertilizer credit, cultivation advance, transport/harvest advance, repayments and outstanding balance. All amounts are synthetic demo values.
- GIS problem-plot simulation overlay with animated pulse markers for rule-based demo alerts. It is not a live remote-sensing diagnosis.
- Four interface themes: Emerald Green, Ocean Blue, Harvest Gold and Graphite.
- Theme selection is stored locally in the browser.
