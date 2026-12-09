# Niger Delta Gas Flaring Dashboard, 2012–2024

A public, interactive dashboard of every gas flare that VIIRS Nightfire detected in the nine Niger Delta states of Nigeria from 2012 to 2024, with the carbon monoxide and methane results of my study *Satellite attribution of trace gases to gas flares in the Niger Delta, Nigeria, 2012–2024: a transport-corrected framework with null tests*.

**Live dashboard:** https://progress-akpan-portfolio.vercel.app/projects/niger-delta-gas-flaring/map/
**Project write-up:** https://progress-akpan-portfolio.vercel.app/projects/niger-delta-gas-flaring/
**Preprint (under review):** Akpan, P. P. (2026). Research Square. https://doi.org/10.21203/rs.3.rs-11798156/v1

## Key findings

| Finding | Value |
|---|---|
| Flared gas, nine Niger Delta states | 9.69 BCM (2012) → 6.58 BCM (2024), −32% |
| Offshore vs onshore decline | −46% vs −20% |
| Active onshore flares | 103 (2012) → 133 (2024) |
| Mean volume per flare | −37% |
| New or relit flares in 2024 | 31, the most of any year |
| Satellite vs operator-reported volumes | within 5.7% over 2021–2024; VIIRS 13.0% higher in 2023 and 20.4% higher in 2024 |
| Placebo-adjusted CO excess, 170 onshore flares | +78 µmol/m² (95% CI 14–142), largest within 2 km |
| Conventional wind-rotated estimate | 241 µmol/m², about three times too large |
| Flare SO₂ and offshore CO | below TROPOMI detection |
| Bias-corrected XCH₄ over the flaring zone | +5.3 ppb (95% CI 2.4–8.1), positive in 17 of 21 well-sampled months; regional, not attributed to individual flares |

These are concentration differences seen from orbit, not emission rates.

## What the dashboard shows

- **Flaring change:** each of the 310 persistent flare sites coloured by status (active in 2012 and 2024 and decreased or increased, new since 2012, stopped by 2024, intermittent), sized by volume.
- **CO excess:** the placebo-adjusted fixed-sector CO excess at each flare (2019–2024).
- **Methane anomaly:** the 0.1° bias-corrected XCH₄ anomaly grid (November–February 2019–2024).
- Filters by state and by onshore/offshore, with headline figures and charts of annual volume, active flare counts and monthly methane.

## Repository layout

```
web/
  index.html      Leaflet + Chart.js dashboard (open directly in a browser)
  data.js         compact data bundle used by the dashboard
data/
  gas_flares_viirs_2012_2024.csv                   310 flare sites, volumes, status
  per_flare_CO_excess.csv                          fixed-sector CO excess per flare
  placebo_points.csv                               249 flare-free control points
  xch4_anomaly_cells.csv                           0.1° methane anomaly grid
  flared_volume_by_state_bcm_2012_2024.csv         annual BCM by state
  onshore_offshore_volume_and_counts_2012_2024.csv annual BCM and flare counts
  flare_turnover_2012_2024.csv                     active and new flares per year
  methane_monthly_anomaly_flaring_zone_ppb.csv     21 well-sampled months
gee/
  TCMSAF_dashboard_SO2_monthly_export.ipynb        Colab/Earth Engine export of monthly regional SO₂ (flaring zone vs background)
```

## Run locally

```
cd web
python -m http.server 8000
# open http://localhost:8000
```

## Method in brief

1. Yearly VIIRS Nightfire detections matched across years within 1 km to give 310 persistent sites.
2. For every Sentinel-5P TROPOMI overpass (2019–2024), CO and SO₂ averaged in eight fixed compass octants around each flare, labelled downwind or background from ERA5 winds at 13 UTC.
3. Null tests: the same design at 249 flare-free placebo points (mean subtracted from every flare) and crosswind sectors to measure the background gradient.
4. Methane: bias-corrected XCH₄ compared between a 20 km zone around onshore flares and a latitude/longitude background surface fitted to land cells at least 50 km from any flare.

Full method, statistics and references are in the preprint.

## Data sources

- VIIRS Nightfire flare volumes: Earth Observation Group, Payne Institute, Colorado School of Mines
- Sentinel-5P TROPOMI CO, SO₂, XCH₄: Copernicus / ESA, via Google Earth Engine
- ERA5 hourly winds: ECMWF / Copernicus Climate Change Service
- State boundaries: FAO GAUL 2015
- Basemap: Esri

## Citation

Akpan, P. P. (2026). *Satellite attribution of trace gases to gas flares in the Niger Delta, Nigeria, 2012–2024: a transport-corrected framework with null tests* [Preprint]. Research Square. https://doi.org/10.21203/rs.3.rs-11798156/v1

## Licence

Code: MIT. Derived data are shared for transparency with attribution to the original providers above; check each provider's terms before reuse.
