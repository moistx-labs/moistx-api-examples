<img src="https://moistx.com/assets/moistx_logo-BNq5fFti.png" alt="MoistX logo" width="200"/>

# MoistX API Examples

Example notebooks showing how to use the [MoistX API](https://moistx.com/api/) to fetch and
analyse satellite-derived surface soil moisture (SSM, 0–5 cm) data: a gap-free map for every day at
20 m, from Sentinel-1, Sentinel-2, Landsat 8/9 and NISAR with weather data between satellite passes,
and, near ground stations, calibrated against the stations' probes.

The examples use farmland in **Kozani, Greece** (daily maps from 10 October 2026), a public demo
region that any MoistX account can access: a 3 ha arable field (`example_field.geojson`) and, in `04`,
the ~120 ha of fields around it (`example_fields.geojson` outlines four of them, digitised from satellite
imagery). Change the field, point and dates to run them on your own area.

Every notebook has a `CALIBRATED` setting. With `'auto'` (the default) it first asks the API whether your key
can get calibrated values there and, if so, runs on them; otherwise on raw values. `True` / `False` forces
either. The saved outputs use raw values: calibrated values are made with a station owner's readings and
are available only to them.

## The MoistX API

- **Docs:** [Swagger UI](https://moistx.com/api/docs) · [ReDoc](https://moistx.com/api/redoc)
- **Auth:** pass your key as an `X-Api-Key` header. Get one from your
  [MoistX Dashboard](https://moistx.com/dashboard).
- **Key endpoints used by these notebooks:**

  | Endpoint | Used by |
  |----------|---------|
  | `GET /get/point/soil-moisture` | `01_getting_started.ipynb` — daily time series for a single lat/lon |
  | `POST /get/grid/soil-moisture` | `03_field_soil_moisture_map.ipynb` — every pixel of a polygon as GeoJSON points, with its daily time series |
  | `POST /get/file/soil-moisture` | `02_irrigation_detection.ipynb`, `04_calibrated_field_monitoring.ipynb` — clipped GeoTIFFs for a polygon |

  The API also has `POST /get/polygon/soil-moisture` (daily mean of a polygon); see the docs.
  All accept a maximum 365-day date range per request; the polygon-based endpoints cap the
  polygon at 1,000 hectares.

- **Calibrated values:** owners of a ground station connected to MoistX can add `calibrated=true` to
  any endpoint to get soil moisture calibrated against their probes: a linear correction fitted on the
  days a satellite observed the station's pixel and refitted every day, applied around the station
  (`403` for other users, `404` away from the station). Calibrated GeoTIFFs are named
  `*_SM_5cm_calibrated_cropped.tif`.

- **Per-value metadata:** besides soil moisture, the API reports per pixel
  - `sensors` — which sensors contributed to the value (`Sentinel-1`, `Sentinel-2`,
    `Landsat-8/9`, `NISAR`); none on gap-filled days
  - `quality` — an NDVI quality flag from the most recent valid optical NDVI within 30 days:
    `good` (NDVI < 0.75), `poor` (NDVI ≥ 0.75, dense vegetation — less reliable estimate) or
    `unknown` (no clear optical image)
  - `obs_type` — for daily maps: `observed` by a satellite that day, `interpolated` between
    observations, or `extrapolated` after the last one (guided by the weather); `frozen` when the soil is at or
    near freezing: there is no estimate that day and `sm_0_5cm` is `null`
  - `age_days` — days between the value and the satellite observation it relies on
  - `status` — `provisional` for recent days, `final` once the final weather data and all
    satellite images around the day are in (about 19 days later)

  The point endpoint returns them in the JSON response; the file endpoint adds them as
  separate `_sensors` / `_flag` / `_obs_type` / `_age_days` GeoTIFFs when called with
  `include_metadata=true` (`_obs_type`: 0 observed, 1 interpolated, 2 extrapolated, 3 frozen; the status is
  the `product_status` tag of each GeoTIFF). They are `null` / absent in regions where this information isn't available yet.

### Data license & attribution

Data is free to use, share, and modify (including commercial use), provided you attribute
MoistX: *"Data provided by MoistX (https://moistx.com)"*. The underlying satellite/model
sources carry their own attribution requirements:

- **Sentinel-1 / Sentinel-2:** Copernicus Sentinel data, processed by MoistX, used in
  accordance with the Copernicus Sentinel Data Terms and Conditions.
- **ERA5-Land:** Generated using Copernicus Climate Change Service (C3S) information from
  the Copernicus Climate Data Store.
- **Landsat 8/9:** Courtesy of the U.S. Geological Survey and NASA.
- **NISAR:** Contains NISAR L-band data courtesy of NASA, distributed by the Alaska Satellite
  Facility DAAC, used under [NASA's Data Use Guidance](https://www.earthdata.nasa.gov/engage/open-data-services-software-policies/data-use-guidance).

## Setup

**pip:**
```bash
pip install -r requirements.txt
```

**conda** (recommended if you don't already have a working `rasterio`/`geopandas` install —
conda resolves their compiled GDAL/GEOS dependencies more reliably than pip on most systems):
```bash
conda env create -f environment.yml
conda activate moistx-api-examples
```

Both install the same set of packages, including JupyterLab — skip that part of
`requirements.txt`/`environment.yml` if you're already running notebooks through VS Code,
Colab, or another environment that provides its own kernel.

Get an API key from [moistx.com/dashboard](https://moistx.com/dashboard), then create a
`.env` file in the repo root with:

```
MOISTX_API_KEY=your_key
```

(copy `.env.example` as a starting point). Each notebook's setup cell loads it
automatically via `python-dotenv`. `.env` is gitignored, so your key is never committed —
never commit it or paste it directly into a notebook cell.

## Notebooks

### `01_getting_started.ipynb`

The minimal end-to-end example: authenticate, query daily soil moisture for a single point
(`GET /get/point/soil-moisture`), load the response into a pandas DataFrame, plot a time
series coloured by whether each day was observed by a satellite or gap-filled (with
`poor`-quality values drawn as hollow markers). It first checks whether your key can get calibrated values
for the point (`calibrated=true`, station owners) and, if so, uses them and compares them with raw.

### `02_irrigation_detection.ipynb`

A more advanced workflow that detects irrigation and rain events from SSM time series:

1. Auto-generate a ring buffer around a field polygon
2. Download clipped GeoTIFFs for the field and buffer via `POST /get/file/soil-moisture` (cached locally under `cache/`),
   calibrated when your key can get calibrated values for both (`CALIBRATED`),
   keeping only values observed by a satellite that day (`OBSERVED_ONLY`, for daily maps) and
   optionally dropping pixel observations flagged `poor` quality (`EXCLUDE_POOR_QUALITY`)
3. Cluster buffer pixels into non-irrigated reference vs. potentially-irrigated groups (K-means)
4. Compare the field with the reference on each acquisition (field − reference), so weather and sensor offsets
   cancel out, and classify wetting as **rain** (widespread jump across the buffer) or **irrigation**
   (the field wets more than its surroundings while the buffer stays stable)
5. Summarise detected events with a confidence score

The reusable logic behind this notebook lives in `helpers.py` (detection pipeline) and
`plotting.py` (the chart), keeping the notebook itself to short, readable calls.

### `03_field_soil_moisture_map.ipynb`

Visualizes **per-pixel** (not averaged) surface soil moisture inside a field boundary:

1. Load a field boundary from any OGR-supported vector file (GeoJSON, Shapefile, GeoPackage, ...)
2. Get every pixel of the field via `POST /get/grid/soil-moisture` (GeoJSON points, cached locally under `cache/`)
   with its daily soil moisture, quality flag, sensors and `obs_type`, calibrated against your own
   ground station when your key can get calibrated values there (`CALIBRATED`)
3. Flatten the response into one row per pixel and day
4. Pick a date from an interactive calendar to view that date's pixel-level soil moisture on a map (hover for quality, sensors and whether the value was observed or gap-filled), with an optional quality flag layer
5. Map the parts of the field that are persistently wetter or drier than the rest of it, and follow the
   wettest and driest third over time

### `04_calibrated_field_monitoring.ipynb`

Soil moisture across the fields of an area (~120 ha), for zone-based irrigation. Runs on calibrated values
when your key can get them for the area (`CALIBRATED = 'auto'`), else on raw values (the saved outputs):

1. Download daily GeoTIFFs (`include_metadata=true`, and `calibrated=true` when `CALIBRATED`) and read
   them into one array (`load_sm_stack`)
2. Follow the area over time, see which days were observed by a satellite and, when calibrated, compare
   with raw
3. Map daily anomalies (each pixel against the area on the same day, so the weather cancels out)
4. Find persistently drier and wetter zones
5. Map the drying rate during a dry spell
6. Compare fields (`example_fields.geojson`): how much wetter or drier than the area, how consistently,
   and how fast they dry
7. Summarise one field: its zones, its drying rate, and its driest pixels on the last day

## `helpers.py`

| Function | Purpose | Used by |
|----------|---------|---------|
| `load_field_geometry` | Load a field boundary from any OGR-supported vector file, reprojected to WGS84 | `03` |
| `compute_ring_buffer` | Build a ring-shaped buffer polygon around a field | `02` |
| `download_sm_files` | Download & locally cache a ZIP of clipped GeoTIFFs from the API (raw or calibrated, optionally with the sensors/quality/obs_type/age_days files) | `02`, `04` |
| `check_calibrated_access` | Whether the API key can get calibrated values for a polygon (asks the polygon endpoint with `calibrated=true`) | `02`, `03`, `04` |
| `fetch_sm_grid` | Per-pixel SM of a polygon (plus sensors, quality flag, obs_type, age_days and status) from the grid endpoint into a DataFrame, cached locally | `03` |
| `load_pixel_timeseries` | Extract per-pixel SM values (plus sensors, quality flag, obs_type and age_days, when downloaded) from a list of GeoTIFFs into a DataFrame | `02` |
| `load_sm_stack` | Read the maps of one polygon into a (time, row, col) array, with obs_type | `04` |
| `compute_pixel_features` | Compute per-pixel temporal features (mean, std, jump count) | `02` |
| `find_reference_pixels` | K-means clustering to identify non-irrigated reference pixels | `02` |
| `compute_jump_fractions` | Per-acquisition fraction of buffer pixels showing a SM jump | `02` |
| `time_centered_smooth` | Rolling mean centered in calendar time (not acquisition count) | `02` |
| `detect_events` | Classify SM rises as rain or irrigation | `02` |
| `summarise_events` | Print a plain-English summary of detected events | `02` |

## `plotting.py`

| Function | Purpose | Used by |
|----------|---------|---------|
| `plot_field_buffer_map` | Basemap showing the field polygon and its buffer ring | `02` |
| `plot_cluster_map` | Scatter map of buffer pixels by reference/irrigated cluster | `02` |
| `plot_sm_events` | Build the field/reference SM chart with rain & irrigation event markers | `02` |
| `plot_pixel_sm_map` | Per-pixel SM map for a single date, continuous color scale, optional quality flag layer | `03` |
| `plot_pixel_pattern_map` | Per-pixel map of a signed value, e.g. each pixel's mean difference from the field | `03` |

## `cache/`

Downloaded GeoTIFFs and grid responses (`grid.geojson`) are cached here, keyed by an MD5 hash of the request polygon, date
range, whether sensors/quality files were requested and whether the values are calibrated — re-running a notebook with the same parameters reads from disk instead of hitting
the API again. Safe to delete at any time; it will be repopulated on the next run.
