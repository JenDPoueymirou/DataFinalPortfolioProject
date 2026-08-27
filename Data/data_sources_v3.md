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

### OWID — Annual area burnt per wildfire vs. number of fires — CONFIRMED, direct API
- Fetchable directly in Python or R, no download step needed:
  - Python: `pd.read_csv("https://ourworldindata.org/grapher/annual-area-burnt-per-wildfire-vs-number-of-fires.csv?v=1&csvType=full&useColumnShortNames=true")`
  - R: `read.csv(...)` same URL
  - Metadata (both languages): same URL with `.metadata.json` instead of `.csv`
- What it gives: every country + region, 2012-2026, with `events` (fire count) and
  `area_ha_per_wildfire` (average burned hectares per fire) columns already computed.
- Coverage note: does NOT reach back to 2003 — not usable for the 2003-outlier
  analysis, but a clean, ready-made source for the general international
  (park -> country -> world) comparison in Dream tier.
- Spot-checked: Portugal's average fire size varies year to year in a way consistent
  with the "extreme outlier years" pattern already documented (e.g. 2024 average
  ~324 ha/fire vs. 2014 ~134 ha/fire).

### MCD64A1 burned area by landcover class — CONFIRMED, already downloaded
- File: `MCD64A1_burned_area_full_dataset_2002_2024.csv` (already in hand)
- Source: same GWIS Country Profile downloads page, MODIS MCD64A1 product,
  broken down by land-cover class (the richer version of the plain GLOBFIRE
  burned-area totals).
- Structure: 996,360 rows, columns `year`, `month`, `gid_0`, `country`,
  `gid_1`, `region`, then burned hectares split into `forest`, `savannas`,
  `shrublands_grasslands`, `croplands`, `other`.
- Lets us say specifically how much of any region's burned area was forest
  vs. cropland vs. other land cover, not just a single total — a genuine
  enrichment over the GLOBFIRE country-level totals above.

### GFED (Global Fire Emissions Database) emissions — CONFIRMED, already
### downloaded, region-level (better than GFAS for our specific area)
- File: `emission_gfed_full_2002_2024.csv` (already in hand)
- Source: same GWIS Country Profile downloads page as GFAS.
- Structure: ~1,039,681 rows, columns `year`, `month`, `gid_0`, `country`,
  `gid_1`, `region`, then `CO2`, `CO`, `TPM`, `PM25`, `TPC`, `NMHC`, `OC`,
  `CH4`, `SO2`, `BC`, `NOx`.
- **Coverage correction:** earlier in this project I described GFED from
  general knowledge as covering 1997-2016 — that was wrong, not checked
  against this actual file. This file covers **2002-2024**.
- **Has full region-level (`gid_1`) coverage for Portugal** (confirmed:
  5,760 rows, all filled, using the same `PRT.X_1` codes as GLOBFIRE and
  MCD64A1) — unlike GFAS, which is country-level only. This means GFED can
  actually be joined to our Montesinho-region fire data directly, making it
  the better emissions source for region-specific (not just national)
  correlation work.

### FAO fire emissions — CONFIRMED, already downloaded, large file
- File: `emission_fao_full_2002_2024.csv` (already in hand)
- Source: same GWIS Country Profile downloads page, UN Food and Agriculture
  Organization emissions estimates.
- Structure: ~5.2 million rows (425MB) — large. Columns `year`, `month`,
  `gid_0`, `country`, `gid_1`, `region`, `pollutant` (long format: one row
  per pollutant type, e.g. `co`, `ch4`), then burned/emission values broken
  down by land-cover class (`closed_shrublands`, `croplands`, `forest`,
  `grassland`, `open_shrublands`, `peatlands`, `savanna`, `woody_savanna`).
- A third, independent emissions estimate (alongside GFAS and GFED) — useful
  for cross-checking rather than a primary source on its own. Given the file
  size, filter down to Portugal/Bragança before loading into a notebook
  rather than working with the full global file.

### GFAS (Copernicus Global Fire Assimilation System) emissions — CONFIRMED, already downloaded
- File: `emission_gfas_full_2003_2024.csv` (already in hand)
- Source: Copernicus Atmosphere Monitoring Service (CAMS), via the same GWIS
  Country Profile downloads page as the burned-area file.
- Structure: 70,656 rows, 256 countries, monthly, 2003-2024. Columns: `year`,
  `month`, `gid_0`, `country`, `gid_1`, `region`, then `CO2`, `C`, `PM25`, `TC`,
  `NMHC`, `OC`, `CH4`, `SO2`, `BC`, `NOX`.
- **Country-level only** — `gid_1`/`region` are empty for every row, so this
  cannot be joined to the region-level fire polygon data below. Use at the
  national level only (fits the "park -> country -> international" zoom-out).
- This is the source of the Portugal August 2003 finding: ~10.19 million tons
  CO2 in that single month, dramatically above any other month in the file —
  independently corroborated (see "Why 2003 was an outlier" section below).

### ICNF Burnt Area Shapefile, 2000-2008 — CONFIRMED, already downloaded
- Files: `ardida_2000_2008.shp/.shx/.dbf/.prj/.cst` (already in hand)
- Source: ICNF via WFS — `http://si.icnf.pt/geoserverplinia/BDG/ows?service=WFS&version=1.0.0&request=GetFeature&typeName=BDG%3Aardida_2000_2008&outputformat=SHAPE-ZIP`
  (also browsable at https://sigservices.icnf.pt/server/rest/services/BDG/areas_ardidas/MapServer)
- Structure: 10,981 polygons nationally, columns `Ano` (year), `AreaHaSIG`
  (hectares), `geometry`. CRS: EPSG:3763 (Portuguese national grid).
- Filtered to Montesinho park boundary (via spatial intersection with RNAP,
  below) and years 2000-2003: **131 real fire polygons**, matching our core
  dataset's time window. Real burned-hectare values, real coordinates.
- Known limitation: no cause-of-fire field in this particular file (that only
  exists in ICNF's newer 2009+ per-year layers). No exact date either, only year.
- Explains the 517-CSV-vs-131-GIS gap: MODIS (the satellite source behind this
  file) can only reliably detect fires ≥~120 ha (Giglio et al.), while the core
  CSV records fires down to 0.01 ha — a ~12,000x difference in detection floor.

### ICNF RNAP (Rede Nacional de Áreas Protegidas) boundary — CONFIRMED, already downloaded
- Files: `rnap.shp/.shx/.dbf/.prj/.cst` (already in hand)
- Source: ICNF via WFS — `http://si.icnf.pt/geoserverplinia/BDG/ows?service=WFS&version=1.0.0&request=GetFeature&typeName=BDG%3Arnap&outputformat=SHAPE-ZIP`
  (also browsable at https://sigservices.icnf.pt/server/rest/services/BDG/RNAP/MapServer)
- Structure: 55 protected areas nationally, columns `nome_ap`, `classifica`,
  `area_ha`, `sigla`, `geometry`. CRS: EPSG:3763.
- Montesinho is row `nome_ap == "Montesinho"`, `sigla == "PNM"`,
  `area_ha == 74224.89` — matches Wikipedia's 742.25 km² exactly, confirming
  this is the correct, real park boundary (not an estimate).
- This is the real boundary used to filter the burnt-area shapefile above by
  true spatial intersection, replacing the earlier rough bounding-box guess.

### Elevation (DEM) for Portugal — found, download needs care
- Best source: University of Porto / CIIMAR, pre-processed for Portugal, no
  login required: https://www.fc.up.pt/pessoas/jagoncal/dems/
- Recommended file: ALOS AW3D30 (rated best quality of 4 sources tested by the
  page's own authors), 25m resolution, already in EPSG:3763:
  `http://gis.ciimar.up.pt/gisData/dems/dem_aw3d_pt_25m.tif`
- **Download gotcha (hit this once already):** clicking the link normally can
  trigger the browser to open/render the raw TIFF and "print to PDF" it,
  which strips the georeferencing and produces a huge, useless PDF. Instead,
  right-click the download icon and choose "Save Link As" / "Download Linked
  File" to get the raw `.tif` directly.
- Official alternative (needs free registration): DGT CDD Portal,
  https://cdd.dgterritorio.gov.pt/ — higher resolution (0.5-2m) but more setup.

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
- **GWIS Statistics Portal weekly PDF report** ("Wildfires in Europe, 01 Jan -
  25 Aug 2026") — a live dashboard snapshot, not a downloadable dataset. Useful
  for narrative context/current stats only, not for the historical analysis.

---

## Reference papers (methodology, benchmarks, context — not data files)

### Dong, Wu, Sun & Ding (2022) — Wildfire Prediction Model Based on Spatial
### and Temporal Characteristics (Sustainability, open access)
- https://www.mdpi.com/2071-1050/14/16/10107
- Reuses our exact core dataset; real terrain map of the park (Figure 1, built
  from DGT's digital terrain model — same elevation source family we're using).
- Real XGBoost benchmark for a "fire occurred" classifier on this dataset:
  ACC=0.8132, F1=0.7862, AUC=0.8052 — useful comparison point if we build the
  Dream-tier fire-occurred classifier.
- Flags the Modifiable Areal Unit Problem (MAUP) as a limitation of grid-based
  spatial analysis — worth a caveat sentence in our own report since we use a
  similar grid/region approach.
- Notes a non-weather driver: seasonal sheep grazing (up to ~5,000 sheep moved
  to higher elevations May-Aug) as a contributing factor to fire timing.

### Garcia, Campos, Silva et al. (2024) — Biodiversity dataset and atlas of the
### special area of conservation Montesinho/Nogueira, Portugal (Biodiversity
### Data Journal, open access)
- Paper: https://pmc.ncbi.nlm.nih.gov/articles/PMC11019261/
- Data download (CC0, public domain): https://zenodo.org/doi/10.5281/zenodo.7657330
- 31,871 species occurrence records (flora, amphibians, reptiles, birds,
  mammals), real lat/long (EPSG:4326), 2000-2022, same region as our project.
- Intended use: dashboard/map narrative layer ("what's at risk where fires
  occur"), not a modeling feature — occurrence data doesn't cause fires, so
  using it as a predictor would be a stretch. Good for overlaying against the
  real fire polygons above to show habitat overlap.

### JRC/EFFIS (2008) — Proposal for a Harmonized Methodology to Assess
### Socioeconomic Damages from Forest Fires in Europe (European Commission)
- https://data.effis.emergency.copernicus.eu/effis/reports-and-publications/forest-focus-studies/FireDamagesJRC_Finale.pdf
- A methodology report, not a dataset — proposes formulas for valuing fire
  damage across 7 functions: wood production, non-wood forest products,
  tourism/recreation, hunting, soil protection, carbon sequestration, and
  biodiversity, plus fire-suppression and property-damage costs.
- Includes real published reference values usable directly: e.g. reforestation
  cost €3,000-5,000/ha (EU standard programs), recreation value €3-10/visit
  (Italy, 50+ surveys), standard felling/logging cost tables by slope/distance.
- Real comparative case studies with dollar figures: Italy, Turkey, Costa Rica,
  and Indonesia's 1997 fires (~$2.8 billion in damage across 5 million ha).
- **Intended use: a valuation layer on top of our existing burned-area
  prediction, not a new trained model.** We lack per-fire economic-damage
  labels to train a supervised model on, but we can apply these published
  formulas/reference values to convert our model's predicted hectares into an
  estimated € cost — turning "predicted area burned" into a number a
  non-technical audience finds meaningful. Fits as a dashboard feature or
  report section, cited to this methodology rather than invented.

### Drought data — SPEI Global Drought Monitor (RECOMMENDED, direct CSV, no login)
- Interactive tool for a location-specific CSV: https://spei.csic.es/map/ — select
  "single grid cell," enter Montesinho's coordinates (41.9, -6.87), pick a time
  scale (SPEI-12 is standard for this kind of drought-fire correlation), and
  download the time series directly via the on-page CSV button.
- Bulk database (whole world, all timescales, no login): https://spei.csic.es/database.html —
  netCDF (1901-2023) or plain-text/CSV split by decade (e.g. `spei12_2000-2009.zip`).
- Source: Spanish National Research Council (CSIC) / Vicente-Serrano, Beguería,
  López-Moreno (2010), *A Multi-scalar drought index sensitive to global
  warming: The SPEI.* Journal of Climate 23(7), 1696-1718.
- 0.5° grid (~55km), monthly, 1901-present — comfortably covers 2000-2003 and
  every other year in scope. This is the primary recommended source for
  confirming/quantifying how dry conditions were in Montesinho specifically.

### Drought data — JRC Global Drought Events Database (event-level, 1951-2016)
- https://publications.jrc.ec.europa.eu/repository/handle/JRC115672
- ~4,800 catalogued SPEI-based drought events (macro-region/country level),
  each with start/end date, duration, intensity, severity, and a mega-drought
  classification score.
- Best use: citing 2003 as an officially catalogued drought event with a real
  severity score, rather than only inferring drought from fire/weather data.

### Drought data — ERA5-Drought (Copernicus Climate Data Store, higher resolution)
- https://cds.climate.copernicus.eu/datasets/derived-drought-historical-monthly
- SPI and SPEI, 0.25° grid (finer than SPEIbase), monthly, 1940-present.
- Requires a free Copernicus CDS account — more setup than SPEI above, so
  lower priority unless the coarser SPEIbase grid proves insufficient.

### Drought/heat projections (future) — already covered
- The World Bank CCKP CMIP6 query pattern documented above (heat/extreme-temp
  projections through 2100) also serves precipitation projection variables via
  the same API — extend that existing query rather than adding a new source
  when this part of the build is reached.

### Drought-fire correlation studies — Portugal/Iberian Peninsula specific
These directly answer "how should we correlate drought with our fire data,"
with real quantified findings already established for this exact region:

- **Parente, Amraoui, Menezes & Pereira (2019), "Drought in Portugal: Current
  regime, comparison of indices and impacts on extreme wildfires."** Science
  of the Total Environment. https://pubmed.ncbi.nlm.nih.gov/31174114/
  — THE key study: nearly all large wildfires (BA≥5000ha) in Portugal 1981-2017
  occurred during drought (97% by SPI, 95% by SPEI); 85-87% during Moderate-
  Severe drought specifically. Strongest statistical relationship at **3-month
  SPI and 3-to-6-month SPEI** — use this timescale when pulling our own SPEI
  data, not a single-month snapshot.
- **Turco et al. (2017), "On the key role of droughts in the dynamics of
  summer fires in Mediterranean Europe."** Scientific Reports.
  https://www.nature.com/articles/s41598-017-00116-9 — confirms SPEI-3 for
  July/August specifically has the strongest link to burned area across all
  Mediterranean Europe, corroborating the 3-month timescale above.
- **Turco et al. (2019), "Climate drivers of the 2017 devastating fires in
  Portugal."** Scientific Reports. https://www.nature.com/articles/s41598-019-50281-2
  — the catastrophic 2017 Portugal fire season (500,000 ha, 120+ deaths)
  attributed to the compound effect of summer drought + high temperature
  together, not either alone (same pattern as our 2003 findings).
- **(2026) "Environmental drivers of burned area and fire severity during the
  2025 extreme fire season in the NW Iberian Peninsula."** Fire Ecology
  (Springer). https://link.springer.com/article/10.1186/s42408-026-00465-9
  — very recent, near-direct methodological template: used SPEI at 1-month and
  3-month scales as predictors in a **Random Forest regression** on burned
  area/severity for 66 large wildfires (520,000 ha, Spain+Portugal, 2025).
  Matches our own planned modeling approach closely.
- **Vicente-Serrano et al., "Assessing the role of drought events on wildfires
  in the Iberian Peninsula."** International Journal of Wildland Fire.
  https://www.sciencedirect.com/science/article/abs/pii/S016819231730031X
  — province-level (66 provinces) analysis 1980-2005; found best correlation
  between SPI/SPEI and log-burned-area at a **2-month timescale**. Useful
  precedent if we do district-level (Bragança) analysis rather than park-level.

### Air quality data
- **QualAr** (official Portuguese network, run by APA — Agência Portuguesa do
  Ambiente): https://qualar.apambiente.pt — historical PM10/PM2.5/CO/O3/NO2/SO2
  data back to ~2001. **Honest coverage gap:** stations are concentrated in
  cities and industrial zones (Porto has 15, Braga has 2); no confirmed
  station found near Bragança/Montesinho. Likely not usable for our specific
  rural location.
- **CAMS European Air Quality Reanalysis** (Copernicus, RECOMMENDED for our
  use case): https://ads.atmosphere.copernicus.eu/datasets/cams-europe-air-quality-reanalyses
  — modeled/gridded product, 0.1° resolution (~10km), covering all of Europe
  including areas with no physical monitoring station, so Montesinho is
  covered despite the QualAr gap above. Notably includes a pollutant category
  literally labeled **"PM Wildfire"** — isolates fire-driven particulate
  matter specifically, directly relevant to correlating our fire predictions
  with air-quality impact.
  - Requires a free Copernicus ADS account.
  - **Unconfirmed:** exact historical start year — verify on the download page
    whether coverage reaches back to 2000-2003 before relying on it for that
    window.

---

## Literature — other studies on this exact dataset, and model citations

- **Breiman, L. (2001). "Random Forests." *Machine Learning*, 45(1), 5-32.**
  DOI: 10.1023/A:1010933404324. The foundational Random Forest paper — cite
  this when justifying Random Forest as one of the compared supervised models.
- **Castelli, M., Vanneschi, L., & Popović, A. (2015). "Predicting burned areas
  of forest fires: An artificial intelligence approach." *Fire Ecology*, 11(1),
  106-118.** DOI: 10.4996/fireecology.1101106. Used genetic programming on this
  exact dataset; found it significantly outperformed standard ML methods
  including SVM (which Cortez & Morais's own original paper found was their
  best method). Peer-reviewed, legitimate.
- **Review context:** a 2020 review paper ("A review of machine learning
  applications in wildfire science and management," arXiv:2003.00646) lists
  essentially every study that has predicted burned area with this exact
  dataset — ANN-based (Safi & Bouroumi 2013, Storer & Green 2016), genetic
  algorithms (Castelli et al. 2015), ANN+SVM (Al Janabi et al. 2018),
  decision-tree-based (Alberg 2015, Li et al. 2018). Useful for a "this
  problem has been studied extensively" literature-context paragraph.
- **Not used:** a paper titled "Prediction of Area Burned by Forest Fires
  (Using Machine...)" by Bhat & Wani, published in IJCRT — flagging this one
  as low-quality/unverifiable. IJCRT shows signs of being a low-tier journal
  with minimal peer review (search results for it were mostly SEO spam text
  about journal approval status). Not recommended as a citation.

### Global context — Siberia/Russia, a different 2003 mechanism
- **Kim, J.-S. et al. (2020), "Extensive fires in southeastern Siberian
  permafrost linked to preceding Arctic Oscillation."** Science Advances.
  https://www.science.org/doi/10.1126/sciadv.aax3308 (AAAS coverage:
  https://www.aaas.org/news/atmospheric-circulation-pattern-triggers-uptick-siberian-fires)
  — found southeastern Siberian fire activity correlates with late-winter
  Arctic Oscillation (r=0.53, significant) and a related North Pacific high-
  pressure pattern that tracks fire spread even more closely.
- **Notable tie-in:** the study specifically notes Russia experienced
  record-breaking fires in 2003 — the same year as Portugal's catastrophic
  season, but via a completely different mechanism (Siberian atmospheric
  circulation vs. Mediterranean drought+heatwave). Useful if the narrative
  wants to show 2003 was a bad year for fires in multiple regions globally,
  each for different regional climate reasons — not a universal cause.
- **Not currently a Dream-tier comparison region** (our six picks are
  Portugal, US West, Australia, Brazil, Africa/Sahel, Indonesia) — this is
  reference/narrative context unless we decide to add Siberia as a seventh
  region.

### Confirmed region code: Bragança = PRT.5_1
- Found directly from the `region` name column already present in GLOBFIRE,
  MCD64A1, GFED, and FAO — no external lookup needed.
- This unlocks region-level (not just country-level) filtering for all four
  of those datasets, using the same code across all of them.

### Region-level finding: 2003 was NOT Bragança's worst year, despite being
### Portugal's worst year nationally
- Using GFED filtered to `gid_1 == 'PRT.5_1'`: Bragança's top years by annual
  CO2 are **2022 (355,953), 2013 (340,668), 2017 (299,079), 2005 (255,204),
  2011 (218,433)** — 2003 ranks only 9th regionally (144,911), despite being
  the nationally-confirmed outlier year (see "Why 2003 was an outlier" below).
- Single worst month for Bragança specifically: July 2022 (265,701 CO2),
  not August 2003 (which is 4th, at 133,772).
- **Why this matters:** the 2003 national catastrophe was concentrated more
  heavily in other parts of Portugal — Bragança's own worst fire years came
  at different times. This is a genuine, checked nuance, not a contradiction
  of the national-level finding — worth including in the report as evidence
  the analysis checked the national narrative against the specific region
  the project is actually about, rather than assuming it applied uniformly.

---

## Why 2003 was an outlier — corroborating sources

Confirmed as a genuine, well-documented extreme year (not an artifact of one dataset)
by four independent sources, each using a different method/agency:

- **Copernicus/CAMS** (atmosphere.copernicus.eu/copernicus-record-wildfires-emissions-portugal):
  confirms ~1 megatonne of carbon was Portugal's prior September record, set in 2003 —
  from the agency that produces the GFAS emissions data we're using.
- **Peer-reviewed study, Atmospheric Chemistry and Physics** (acp.copernicus.org/articles/11/2625/2011/):
  independent estimate (Landsat burn maps + biomass models, not satellite assimilation)
  puts 2003 emissions at 5,655 Gg CO2-equivalent — that study's own maximum year across
  1990-2008. Note: different method/units than GFAS (CO2-equivalent all-gas annual total
  vs. GFAS's CO2-only monthly satellite estimate) — don't expect the raw numbers to match
  exactly, the point is both methods independently flag 2003 as the outlier.
- **NASA Earth Observatory** (science.nasa.gov/earth/earth-observatory/forest-fires-in-portugal-11870/):
  real MOPITT/Terra satellite imagery from Aug 2003 showing the actual carbon monoxide
  plume spreading north across Europe — usable as a real visual, not a stock photo.
- **OECD policy report** (oecd.org, "Taming Wildfires in the Context of Climate Change:
  Portugal"): confirms 2003 (with 2005) pushed Portugal's entire land-use/forestry sector
  from a net carbon sink to a net carbon source that year — a national-level consequence.

**Root cause, per multiple academic sources:** the August 2003 European heatwave, combined
with prior drought — not either factor alone. During that heatwave, 25,000+ fires were
recorded across Europe (650,000 ha burned); Portugal alone accounted for ~390,000 ha
(60% of the European total), described at the time as the highest value recorded in
decades. Estimated financial impact to Portugal: >€1 billion. 2003, 2005, and 2017 share
this same drought+heatwave pattern in the literature.

## Notes for implementation
- None of the external sources are needed for the Tight or Better tiers — those run
  entirely on the local `forestfires.csv`.
- When Dream-tier work starts, get FIRMS and CCKP keys/access first (both are free
  and fast); Copernicus can wait since it needs more setup.
- FIRMS data uses a different schema than the core dataset (hotspot detections vs.
  per-fire records with FWI indices) — treat all external sources as separate,
  aggregated comparison layers, not something to merge row-by-row into the core CSV.
