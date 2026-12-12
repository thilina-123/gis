Sugarcane IQ V10.5 – 100-Plot Register and Exact Table-to-Map Linking

Scope:
- This update changes only the second workspace, “New & Removed Cultivation Lands”.
- The primary Land Monitoring workspace and its data/modules/calculations were not intentionally modified.

Changes:
1. The second workspace GIS map continues to display a fixed sample of 100 polygons from the 7,330-feature source GeoJSON.
2. The Land & Movement Register now includes all 100 displayed sample plots, plus the existing 8 land movement demo records.
3. Added table columns: Plot ID, Farmer, GND, Field Officer, Area (acres), Land Status, Crop Condition, Fertilizer (kg), Harvest (t), Revenue (LKR), Planting/Effective Date, Reason/Data Type, and Map Action.
4. Added an Existing Sample table filter. Search works across the displayed record attributes.
5. Clicking any of the 100 sample plot rows (or its View on map button) flies to the exact source polygon geometry, highlights it, and opens an animated farmer/land profile popup.
6. Popup includes farmer, plot, GND, field officer, area, status, crop condition, fertilizer, harvest, revenue, variety, and Google Maps navigation.
7. Added an Existing GIS Sample Plots dashboard count.
8. The second workspace UI contains English labels; no Sinhala-script UI strings were found in that section during inspection.

Data integrity and demo notes:
- All 100 table rows correspond to the same 100 sample features used on the second workspace map.
- Where the synthetic CSV has a spatial plot reference match, its demo attributes are used. Other attributes are generated demonstration values to fill the profile. All rows are labelled as demonstration data in the popup/description and must not be treated as verified financial or operational records.
- Source GIS plot identity and geometry are used for exact map zoom; the farmer and operational details may be synthetic.
- Existing 8 land movement records are retained.
- The first Land Monitoring workspace was not changed by this patch.

Validation:
- All inline JavaScript blocks passed Node syntax checking.
- ZIP archive integrity test passed.
- Browser end-to-end testing was not performed.
