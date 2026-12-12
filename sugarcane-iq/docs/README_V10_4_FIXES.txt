Sugarcane IQ V10.4 – Workspace Return + Land Register Map Focus Fix

Fixes:
1. The main Land Monitoring workspace now has a visible floating “Switch Workspace” button at the bottom-right. It returns to the three-workspace selector. It is hidden in the workspace picker and other modules.
2. Opening the second workspace now explicitly initializes the Leaflet map and calls invalidateSize after the screen becomes visible.
3. Every Land Movement Register row is clickable (mouse and keyboard). Clicking a row invokes focusLandMovement().
4. The map zooms to the saved geometry when the movement record has one, or to exact source geometry when Plot_no / Plot_name_ / Farmer_Nam matches.
5. When no exact ID/name match exists, the demo falls back to the first available plot in the same GND. The animated popup clearly warns that this is a GND-level sample location and not a verified exact plot-to-farmer link.
6. The animated map popup includes movement reference, plot, farmer, GND, registered extent, date, reason/status, GIS source attributes when available, and Google Maps navigation.
7. The selected polygon is highlighted with a yellow dashed border and the map flies to its bounds.

Validation:
- All inline JavaScript blocks passed Node syntax checking.
- ZIP archive integrity test passed.
- No full browser end-to-end test was performed in this environment.

Data caveat:
The built-in land movement demo rows (e.g. NEW-PL-001) do not contain verified joins to the existing source plot IDs. Therefore the GND fallback is only for visual navigation and is explicitly labelled. For exact plot navigation, populate each movement record with its verified source Plot_no, coordinates, or digitized polygon geometry.
