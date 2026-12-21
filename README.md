# Road Safety Hotspots in Buenos Aires — Spatial Analysis & Clustering

Where do serious and fatal road crashes concentrate in Buenos Aires, and how can that guide road-safety policy?
This project analyses **62,076 victim records (2019–2024)** from the city's open data portal, using geospatial
processing and unsupervised learning (DBSCAN, K-Means, H3 hexagonal indexing, OpenStreetMap street-network topology).

*Project carried out during an exchange semester at the Universidad de Buenos Aires (FIUBA), course
"Ciencia de Datos Aplicada al Transporte". The notebook and the full report are in Spanish.*

<p align="center">
  <img src="figures/puntos_negros_dbscan.png" width="520" alt="23 DBSCAN hotspots of serious and fatal crashes in Buenos Aires">
</p>

## Key results

- **23 crash hotspots** detected with DBSCAN (radius 100 m, ≥ 8 serious/fatal cases), grouping 251 of the 3,056 serious or fatal cases (8%). The remaining cases are spatially scattered.
- **Sensitivity analysis:** a strict setting (50 m, ≥ 10 cases) isolates the **7** most critical intersections (3% of cases), while a wide setting (250 m, ≥ 15 cases) yields **23 neighbourhood-scale zones** (17% of cases): two different scales for two different kinds of intervention.
- **Road-user profiles differ spatially:** motorcycle crashes follow the main avenues across the whole city, car crashes concentrate on the peripheral highways (Av. General Paz), pedestrian crashes cluster in the centre and around transport hubs.
- **Top 10 H3 hexagons** (≈ 0.7 km² each) concentrate 25–34 serious/fatal cases each. Cross-referencing them with the OpenStreetMap street graph shows they are areas with a high density of complex intersections (3.4–3.9 streets per node on average).
- **Temporal patterns:** the evening peak (16:00–19:00) records 62% more crashes than the morning peak (07:00–10:00); men account for about 73% of fatalities.

<p align="center">
  <img src="figures/siniestros_por_modo.png" width="48%" alt="Crash locations by road-user type">
  <img src="figures/top10_hexagonos_h3.png" width="48%" alt="Top 10 most dangerous H3 hexagons">
</p>

## Method

1. **Data integration & cleaning:** inner join of the *crashes* and *victims* tables on the crash ID, normalisation of categorical variables, missing values (`SD`) converted to `NaN`, custom hour parser.
2. **Exploratory analysis:** day of week, peak hours, victim demographics (sex × age × severity).
3. **Geospatial engineering:** GeoDataFrames in WGS84, repair of malformed WKT coordinates with regex, reprojection to a local metric CRS (Gauss-Krüger CABA) to compute real distances, Jenks natural breaks on the distance to the city centre.
4. **Unsupervised learning:**
   - **DBSCAN** with the haversine metric, with a sensitivity analysis on ε and `min_samples` → infrastructure hotspots.
   - **K-Means** (K = 24) → exhaustive partition of the city into operational sectors, profiled by road type, road user and comuna.
5. **Advanced spatial indexing:** Uber **H3** hexagonal grid (resolution 8) and **OSMnx** street-network topology (17,910 intersections), joined spatially to relate crash density to intersection complexity.

**Stack:** Python · pandas · GeoPandas · Shapely · scikit-learn · H3 · OSMnx · mapclassify · Matplotlib / Seaborn · Folium

## Limitations & next steps

- **Victim-level counts.** Each row is a victim, so a crash with several victims weighs more in the density-based clustering. Deduplicating by crash ID would give a crash-level view.
- **No exposure data.** Counts are not normalised by traffic volume, so busy avenues mechanically show more crashes. A risk rate would need traffic counts.
- **Choice of K.** K = 24 was set as an operational parameter (number of sectors), initially to mirror the DBSCAN hotspot count. A data-driven choice (silhouette score, elbow method) is a natural next step.
- **Night vs. peak hours.** With the parameters used, DBSCAN finds a single hotspot in each time window (1.7% vs 1.2% of cases), so no conclusion can be drawn about a difference. A fair comparison would scale `min_samples` to the size of each subsample.
- **Correlation, not causation.** The link between intersection complexity and crash density is descriptive.

## Repository structure

```
├── data/          # Source data (Buenos Aires Data, CC BY) + data README
├── notebooks/     # Full analysis notebook (Spanish)
├── figures/       # Exported figures
├── reports/       # Written report and slides (Spanish)
└── requirements.txt
```

## How to run

```bash
git clone https://github.com/louise-m-c-germain/siniestralidad-vial-caba.git
cd siniestralidad-vial-caba
python -m venv .venv
.venv\Scripts\activate          # Windows  (macOS/Linux: source .venv/bin/activate)
pip install -r requirements.txt
jupyter lab notebooks/analisis_siniestralidad_caba.ipynb
```

The OSMnx step downloads the Buenos Aires street network and needs an internet connection (a few minutes).

## Data

Road crash data from [Buenos Aires Data](https://data.buenosaires.gob.ar/dataset/victimas-siniestros-viales),
Gobierno de la Ciudad de Buenos Aires, licensed under Creative Commons Attribution. Details in [`data/README.md`](data/README.md).

## Author

**Louise Germain**, engineering student at École Centrale de Lille, MSc Data Science (Université de Lille / Centrale Lille / IMT Nord Europe).
[LinkedIn](https://www.linkedin.com/in/YOUR-PROFILE)
