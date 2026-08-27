# Data Sources — Forest Fires Capstone

## Core dataset (used in Tight tier — required)

**Forest Fires (Cortez & Morais, 2007)**
- Files: `forestfires.csv`, `forestfires.names`
- Source: UCI Machine Learning Repository / Cortez & Morais, Univ. Minho
- 517 rows, Montesinho park, Portugal. No API — static CSV, already in `Data/`.
- Citation: P. Cortez and A. Morais. *A Data Mining Approach to Predict Forest Fires
  using Meteorological Data.* Proceedings of the 13th EPIA 2007, pp. 512-523.

---

## External sources (Dream tier — post-Wednesday portfolio work)

### GLOBFIRE / GWIS burnt area dataset — CONFIRMED, already downloaded
- File: `GLOBFIRE_burned_area_full_dataset_2002_2024.csv` (already in hand — place in `Data/`)
- Source: GWIS Country Profile downloads (https://gwis.jrc.ec.europa.eu/apps/country.profile/downloads),
  derived from the GlobFire methodology (MODIS MCD64A1 burnt area product).
- Citation: Artés, T., Oom, D., de Rigo, D., Houston-Durrant, T., Maianti, P.,
  Liberta, G., San-Miguel-Ayanz, J. (2019). *A global wildfire dataset for the
  analysis of fire regimes and fire behaviour.* Scientific Data 6, 296.
  https://doi.org/10.1038/s41597-019-0312-2
- Structure: 194,239 rows, 185 countries, sub-national region (`gid_1`), monthly,
  2002-2024. Columns: `gid_0` (country code), `gid_1` (region code), `year`,
  `month`, `ba_area_ha` (burned hectares), `ba_count` (fire count). No missing values.
- This is a strong Dream-tier international dataset — already covers every region
  planned (Portugal, US, Australia, Brazil, Angola/Africa, Indonesia) at a clean,
  consistent monthly level.
- Use alongside FIRMS (below) rather than as a replacement — different sensors/
  methods (GlobFire derives events from MODIS burnt-area product; FIRMS reports
  raw VIIRS+MODIS hotspot detections), so cross-checking the two is a legitimate
  way to catch outliers or sensor-specific artifacts rather than double work.

### NASA FIRMS (Fire Information for Resource Management System) — comparison source
- Site: https://firms.modaps.eosdis.nasa.gov
- What it gives: satellite-detected fire hotspots — lat/lon, brightness, detection
  confidence, fire radiative power (FRP), acquisition date/satellite.
- What it does NOT give: FWI indices, burned hectares, or fire cause.
- Auth: free MAP_KEY, instant signup at https://firms.modaps.eosdis.nasa.gov/api/area/
- REST endpoint (recent/short windows):
  `https://firms.modaps.eosdis.nasa.gov/api/area/csv/[MAP_KEY]/[SOURCE]/[AREA_COORDS]/[DAY_RANGE]/[DATE]`
  - SOURCE: e.g. `VIIRS_SNPP_NRT`, `MODIS_SP`
  - AREA_COORDS: `west,south,east,north` (e.g. Portugal: `-9.5,36.9,-6.2,42.2`) or `world`
  - DAY_RANGE: 1-10 days per call — for multi-year pulls you loop this or use Archive Download
- Multi-year historical bulk pulls: use Archive Download (Earthdata login required,
  processed async via email) rather than looping the REST API: https://firms.modaps.eosdis.nasa.gov/download/

### GWIS (Global Wildfire Information System) — RECOMMENDED, direct download, no login
- Site: https://gwis.jrc.ec.europa.eu (Copernicus/EU + GEO joint initiative)
- Direct bulk download (ZIP, no login): https://gwis.jrc.ec.europa.eu/apps/country.profile/downloads
- What it gives: fire counts, burned area (hectares), land cover damage, and
  seasonality for every country AND continent, 2002-2024. Exactly the shape
  of data needed for the park -> country -> international comparison, already
  aggregated at the right levels.
- Pre-cleaned versions (also direct CSV download, no login) via Our World in Data:
  - Annual number of wildfires (2012-present, MODIS+VIIRS): https://ourworldindata.org/grapher/annual-number-of-fires
  - Annual burned area by region (2002-2024): https://ourworldindata.org/grapher/annual-area-burnt-by-wildfires-gwis
  - Overview page with more angles (emissions, weekly progression): https://ourworldindata.org/wildfires
  - Note: for burned area / longer history, use GWIS or the OWID burned-area chart
    (back to 2002) rather than the fire-count chart (only back to 2012).

### World Bank Climate Change Knowledge Portal (CCKP) — direct download, no key
- Direct data download page (CSV/XLSX, no API key needed): https://climateknowledgeportal.worldbank.org/download-data
- Historical temperature/precipitation by country, 1901-2022 (CRU dataset) — the
  climate half of the fire/climate correlation.

### Global Forest Watch / Global Nature Watch (World Resources Institute)
- Site: https://www.globalforestwatch.org (rebranded mid-2026 to globalnaturewatch.org)
- What it gives: annual tree-cover-loss data by country/region, with loss attributed
  to different drivers (fire, logging, agriculture, etc.) — useful for the
  fire-vs-climate narrative layer.
- Background article (already found): https://www.wri.org/insights/global-trends-forest-fires
- Tree-cover baseline datasets explained: https://www.globalnaturewatch.org/blog/data/tree-cover-data-comparison/
- Access: mostly via their map/data download UI; no simple key-based REST pull confirmed —
  budget extra time to explore their download tools when this phase starts.

### World Bank Climate Change Knowledge Portal (CCKP)
- Site: https://climateknowledgeportal.worldbank.org
- What it gives: historical + projected temperature/precipitation by country, from
  CRU (historical, 1901-2022) and CMIP6 (projections) — good for a climate-trend line
  to plot alongside fire activity.
- No key required for the aggregated API.
- Example call pattern:
  `https://cckpapi.worldbank.org/cckp/v1/[dataset]_[variable]_[timescale]_[years]_[stat]_[scenario]/[COUNTRY_ISO3]?_format=json`
  - Country-level historical temp for Portugal would use ISO3 `PRT`.
- Confirmed working query pattern (heat/extreme-temp projections, useful for fire-risk
  correlation): monthly max temp, heat-index category, and extreme-heat-day counts,
  1951-2100, across SSP119/245/585 emission scenarios:
  `https://cckpapi.worldbank.org/api/v1/cmip6-x0.25_heatplot_tasmax,hicat,hd45_heatplot,heatplotraw_monthly_1951-2100_median,p90_ssp119,ssp245,ssp585_ensemble_all_mean/[GEOGRAPHY]?_format=json`
  - Replace `[GEOGRAPHY]` with a single ISO3 code first to test (e.g. `PRT`) before
    requesting `global_countries_subnationals`, which returns every country + every
    sub-national region at once — a very large payload, test small first.
- Docs: https://climateknowledgeportal.worldbank.org/download-data

### Copernicus Climate Change Service
- Site: https://climate.copernicus.eu
- What it gives: global fire-weather-index data (same concept as our FFMC/DMC/DC/ISI,
  but worldwide) plus broader climate reanalysis data.
- Access typically via Climate Data Store (CDS) API — requires free account + API key,
  more setup overhead than FIRMS or CCKP. Lowest priority to implement first.

### Not used as a data source
- **Forest Keeper** (forestkeeper.org) — US-focused conservation nonprofit, advocacy
  content only, no downloadable datasets. Kept here for reference only.

---

## Notes for implementation
- None of the external sources are needed for the Tight or Better tiers — those run
  entirely on the local `forestfires.csv`.
- When Dream-tier work starts, get FIRMS and CCKP keys/access first (both are free
  and fast); Copernicus can wait since it needs more setup.
- FIRMS data uses a different schema than the core dataset (hotspot detections vs.
  per-fire records with FWI indices) — treat all external sources as separate,
  aggregated comparison layers, not something to merge row-by-row into the core CSV.
