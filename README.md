# Forest Fires Capstone — Montesinho Natural Park, Portugal

TEPP Phase 2 capstone project: a full EDA-to-dashboard analysis of the Forest Fires
dataset (Cortez & Morais, 2007), asking whether weather and seasonal conditions can
predict how large a wildfire will grow.

### Overview
This project analyzes 517 real forest fires recorded in Montesinho Natural Park,
Portugal, to explore whether weather and seasonal conditions can predict burned
area. It walks through exploratory analysis, preprocessing, unsupervised
clustering, and supervised regression modeling, plus a secondary comparison
testing whether enriching the data with real regional (Bragança-district)
historical fire context improves results. Findings are summarized in the final
report and a Tableau dashboard built for a non-technical audience.

### Project Type
Completed independently (solo), not as part of a team submission.

### Repository Structure
```
├── Archive/                  # superseded drafts, kept for reference (not part of the analysis)
├── code/
│   ├── Preprocessing.ipynb
│   ├── Clustering.ipynb
│   ├── Modeling.ipynb
│   └── regional_enrichment/  # secondary branch: does adding regional context help?
│       ├── RegionalContext.ipynb
│       ├── Clustering_Regional.ipynb
│       └── Modeling_Regional.ipynb
├── EDAs/
│   └── EDA-2forrest_fires.ipynb
├── Data/
│   ├── forestfires.csv           # raw dataset (517 rows, 13 cols)
│   ├── forestfires.names         # official UCI documentation/citation
│   ├── forestfires_clean.csv     # preprocessed + clustered (47 cols)
│   ├── forestfires_clean_regional.csv  # regional-enriched version
│   ├── data_sources_v3.md        # full external-source research log
│   └── ...                       # external comparison datasets (GLOBFIRE, MCD64A1, GFED/GFAS/FAO emissions, park boundaries)
├── Dashboard/                # Tableau workbook
├── Graphics/                 # exported charts used in the report/dashboard
├── docs/
│   ├── DATA_DICTIONARY.md
│   ├── CONTRIBUTING.md
│   ├── CODE_OF_CONDUCT.md
│   ├── GOVERNANCE.md
│   └── references/           # related academic papers (see Methodology)
└── README.md
```

### Getting Started
1. Clone the repo and install dependencies:
   ```
   git clone [repo-url]
   pip install -r requirements.txt
   ```
2. Run the notebooks in this order:
   1. `EDAs/EDA-2forrest_fires.ipynb` — exploratory analysis
   2. `code/Preprocessing.ipynb` — cleaning + feature engineering → `Data/forestfires_clean.csv`
   3. `code/Clustering.ipynb` — unsupervised clustering (adds `cluster`/`cluster_label` columns)
   4. `code/Modeling.ipynb` — supervised regression models
3. Optional secondary branch (regional enrichment — see Key Findings):
   `code/regional_enrichment/RegionalContext.ipynb` → `Clustering_Regional.ipynb` → `Modeling_Regional.ipynb`
4. `Dashboard/` contains the Tableau workbook built from `forestfires_clean.csv`.

### Data
**Core dataset:** Forest Fires (Cortez & Morais, 2007) — 517 fires recorded in
Montesinho Natural Park, Portugal. Source: UCI Machine Learning Repository.
No missing values. Full column-by-column reference: [`docs/DATA_DICTIONARY.md`](docs/DATA_DICTIONARY.md).

> P. Cortez and A. Morais. *A Data Mining Approach to Predict Forest Fires using
> Meteorological Data.* Proceedings of the 13th EPIA 2007, pp. 512-523.

External comparison sources (GLOBFIRE, MCD64A1, GFED/GFAS/FAO emissions,
regional boundaries) are documented in full — including what was tried, what
was used, and why — in [`Data/data_sources_v3.md`](Data/data_sources_v3.md).

### Methodology
1. **EDA** — univariate and bivariate analysis of the target (`area`) and all
   predictors, confirming a log-transform is needed and that no single weather
   variable correlates strongly with fire size.
2. **Preprocessing** — log-transform the target, cyclical + one-hot encode
   `month`/`day`, binary-flag `rain`, scale weather features for clustering.
3. **Unsupervised** — K-means clustering (k=2, chosen by silhouette score) to
   find distinct fire-risk regimes.
4. **Supervised** — Ridge regression, Random Forest, and Gradient Boosting
   compared on the same train/test split, evaluated by MAE/RMSE.
5. **Regional enrichment (secondary)** — a parallel branch testing whether
   adding real historical Bragança-district fire-intensity data (from GFED/
   GLOBFIRE) as extra features changes the clustering or modeling results.

Related work this project draws comparisons against is collected in
`docs/references/` (see Key Findings below).

### Key Findings
- **Fire size is extremely skewed:** 48% of fires burned 0 hectares; raw skew
  ~12.8, reduced to ~1.2 after a `log(area+1)` transform.
- **Fires concentrate in August/September** (~69% of all fires) — Portugal's
  dry season — while `rain` is nonzero in only 8 of 517 fires.
- **No single weather variable predicts fire size well** on its own (strongest
  linear correlation, `temp`, is under 0.10) — consistent with the original
  Cortez & Morais paper's own finding that this is a genuinely hard regression
  problem.
- **Clustering found two distinct fire regimes:** a "High-Danger / Dry" group
  (397 fires) and a "Low-Danger / Damp" group (120 fires), separated cleanly by
  weather profile (silhouette score 0.373).
- **Ridge regression was the best-performing model:** MAE of 1.181 (log-hectares,
  ≈19.76 ha), narrowly ahead of Random Forest (1.188) and clearly ahead of
  Gradient Boosting (1.331).
- **Adding regional historical context barely moved the needle:** re-running
  clustering and modeling with two extra Bragança-district features (from GFED/
  GLOBFIRE) produced almost identical results (clustering silhouette 0.371 vs.
  0.373; Ridge MAE 1.180 vs. 1.181) — a legitimate "we tried it, it didn't help
  much" result rather than a second primary pipeline.

### Future Work
- **Country/global-scale expansion:** [GWIS](https://gwis.jrc.ec.europa.eu) — the
  umbrella system that distributes the GFED/GLOBFIRE data already used in the
  regional branch — has ready-made country-level historical downloads and an
  API. Integrating it directly (rather than hand-downloading CSVs) is the
  natural next step for extending this analysis beyond Bragança to country- or
  global-scale comparisons.
- Further candidate external sources (drought indices, air quality, economic
  damage valuation) are researched and ready to use — see
  [`Data/data_sources_v3.md`](Data/data_sources_v3.md) for what's been
  identified and why.

### How to Contribute
See [`docs/CONTRIBUTING.md`](docs/CONTRIBUTING.md) for commit and workflow
conventions.

### Code of Conduct
This project follows [`docs/CODE_OF_CONDUCT.md`](docs/CODE_OF_CONDUCT.md).

### License
This work is licensed under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/)
— others may view and share this work with credit, but not modify it or use
it commercially.
