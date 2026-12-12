# GIS Projects

## Sugarcane IQ – Smart Plantation Intelligence (V10.8)

A browser-based GIS app for monitoring sugarcane plantations, built on Leaflet. It covers 7,330 plot polygons, GND boundaries, farmer and land registers, crop monitoring, a land-movement workspace with digitizing, and KML / SHP / **PDF map layout** export.

**Live demo:** https://thilina-123.github.io/gis/sugarcane-iq/
Demo login: username `0`, password `0` (browser-side demo only, not real authentication).

### Folder: `sugarcane-iq/`
| File | Contents |
|---|---|
| `index.html` | The full web app, with its data embedded |
| `sugarcane_plots_linked_7330.geojson` | Sugarcane plot polygons |
| `official_gnd_boundaries.geojson` | GND boundary layer |
| `gnd_layer_survey_gnd.geojson` | Survey_GND overlay derived from the plots |
| `sugarcane_plot_attributes_7330.csv` | Joined plot attributes, plus generated ones |
| `uploaded_farmer_master_1000.csv` | Farmer master records (demo) |
| `docs/` | Release notes for each version (V4–V10.8) |

### What's new in V10.8
Workspace 2 → digitizing tools → **Export PDF Map Layout**. It produces an A4 landscape layout containing:
- the map in its current view, on the active basemap
- digitized parcels labelled with their area
- a graticule, north arrow, scale bar and legend
- a parcel schedule
- boundary vertex coordinates for each parcel

### Data notice
Farmer, financial, loan, yield and suitability values are **demonstration or synthetic data**. They are not verified operational records. Digitized areas use a spherical approximation and are not survey-grade.
