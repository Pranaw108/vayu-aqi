# Vayu — Indian air-quality forecasting

[![tests](https://github.com/Pranaw108/vayu-aqi/actions/workflows/tests.yml/badge.svg)](https://github.com/Pranaw108/vayu-aqi/actions/workflows/tests.yml)
![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-forecast-2E8B57)
![DuckDB](https://img.shields.io/badge/DuckDB-query%20layer-FFC107)

A non-commercial, public-interest project that turns the full CPCB monitoring archive
(**71.9 million readings, 546 stations, 2009–2024**) into an AQI engine and a PM2.5 forecast
for Delhi. It is built around one question: *does the forecast beat simply repeating the
current reading?*

## Results

Delhi, 43 stations, tested on October–December 2024. Rolling-origin backtest: three folds of
30 days, each trained only on data before it. Baseline is **persistence** ("tomorrow will be
like now").

| Horizon | Model error (MAE) | Persistence error | Skill vs persistence | Episode hours (≥120 µg/m³) | Episode-onset recall / precision | 80% band covers |
|---|---:|---:|---:|---:|---:|---:|
| **+6 hours** | 41.4 µg/m³ | 63.7 µg/m³ | **+35.0%** | +31.9% | 66.5% / 73.5% | 75.9% |
| **+24 hours** | 49.1 µg/m³ | 56.7 µg/m³ | **+13.3%** | +15.7% | 42.6% / 52.4% | 75.4% |

Persistence can never call an onset, so its recall is 0% by construction. Full reports:
[+6h](reports/model_pm2_5_h6_no_fires_h6.md) and [+24h](reports/model_pm2_5_h24_no_fires.md).

The AQI engine follows the CPCB sub-index rules and matches the published city AQI at
**r = 0.940** ([report](reports/aqi_validation.md)).

### What these results do not show

- **Delhi only, one season.** Nothing here was tested on other cities, or on summer and monsoon.
- **The 24-hour forecast is modest.** It is weakest when the air is calm now (+7.9% skill) and
  catches fewer than half of episode onsets.
- **The 80% prediction band covers about 75–76%**, a little under its target.
- **No live service yet.** Everything runs offline against the archive.
- **Fire data did not help.** NASA FIRMS fire features were built and tested, then dropped:
  once the calendar and yesterday's PM2.5 are accounted for, the fire signal adds nothing
  measurable ([diagnosis](reports/fire_diagnosis.md)).

### Mistakes caught along the way

The first backtest showed only +8.9% skill. The cause was that forecast weather was present on
just 1.7% of rows, because the feature table had been built against a test file. `features.py`
now measures weather coverage and warns below 50%. Several later conclusions were also
retracted in the commit history once a fairer comparison showed they were selection bias.

## Status

| Phase | Module | State |
|---|---|---|
| 1 · Data foundation | Normalise 546 station CSVs, station registry, hourly table, DuckDB query layer | done |
| 2 · AQI engine | CPCB sub-indices, cross-check against published city AQI | done · r=0.940 |
| 3 · Model | Features, baselines, LightGBM, rolling-origin backtest at +6h and +24h | done |
| 3 · Model | Weather-sensor checks (bad sensors quarantined); NASA FIRMS fire features | done · fire features dropped |
| 3 · Model | Static location features (roads, industry, population) | planned, see below |
| 4 · Live + serving | Shared source interface and OpenAQ client | started |
| 4 · Live + serving | HTTP endpoints, frontend, deployment | not started |

173 test functions run in CI on every push. Tests that need the multi-GB archive skip themselves
there; the rules (AQI formula, leakage guards, sensor verdicts) always run.

## Layout

```
pipeline/       data prep, features, training, data-quality checks (offline)
api/            data access (Store), AQI engine, forecast rules, live source clients
reports/        generated markdown reports, committed on purpose
tests/          pytest suite, run in CI
run.py          task runner (works on Windows, unlike a Makefile)
data/           gitignored; raw archive and curated Parquet
```

## Getting started

```bash
pip install -r requirements.txt
python run.py                 # list the tasks

# Point at the raw archive once, so you can skip --raw-root afterwards
export VAYU_RAW_ROOT="/path/to/India datasets"

python pipeline/registry.py                 # ~1 second
python pipeline/normalise.py --sample 5     # quick check, ~20 seconds
python pipeline/normalise.py                # full run, ~10 minutes
python pipeline/build_hourly.py             # hourly table, ~95 seconds
python pipeline/fetch_weather.py            # ERA5 weather, free, ~2 hours
python pipeline/features.py --horizon 6     # feature table
python pipeline/train.py --horizon 6        # backtest + model, ~47 minutes
python pipeline/validate_aqi.py             # AQI cross-check
pytest tests/ -q
```

Each script writes a markdown report to `reports/`. Read those rather than re-running.

### Reading the data

`api/store.py` is the only way the service touches the archive:

```python
from api.store import Store

store = Store()
store.health()                  # row counts, data age, is_live
store.stations()                # mappable stations + latest AQI (for the map)
store.station("DL01")           # one station, with current pollutant values
store.history("DL01", a, b)     # hourly series for a range
store.cities()                  # (rollup, note) — note says what was excluded
```

AQI is never computed in SQL. The store pulls the readings a station needs and
hands them to `api/aqi.py`, so the CPCB rules have one implementation.

## Datasets

**No data is redistributed in this repository.** `data/` is gitignored — the raw archive is
6.5 GB and the curated Parquet 2.9 GB. Get the data from the sources below and point
`VAYU_RAW_ROOT` at it.

### What the project reads

| File(s) | What it is | Rows |
|---|---|---|
| `<state>/<CODE>.csv` × 546 | Station readings at 15-minute resolution, 2009–2024. CPCB CAAQMS format: PM2.5, PM10, NO, NO₂, NOx, NH₃, SO₂, CO, O₃, plus weather (temp, humidity, wind, pressure) and BTX volatiles | 71,862,029 |
| `stations.csv` | Station registry: code, city, state, PIN, latitude, longitude, elevation, and three derived terrain features | 553 |
| `IndiaPopularCity.csv` | Daily city-level pollutants **with a published AQI and category** — used only to cross-check the AQI engine | 25,555 |

### Where this data comes from

**Station readings — Central Pollution Control Board (CPCB), India.** The national
Continuous Ambient Air Quality Monitoring Station network. Official access points:

- [CPCB CCR portal](https://app.cpcbccr.com/ccr/) — advance search, downloadable per station
  and pollutant. Note the portal limits a 15-minute request to roughly one week per station,
  so assembling a multi-year, all-station archive means many requests.
- [Real time AQI on data.gov.in](https://www.data.gov.in/resource/real-time-air-quality-index-various-locations) — free API key, current readings only, no history
- [OpenAQ](https://openaq.org/) — mirrors Indian CPCB data with a documented API

> **Provenance gap.** The archive used here arrived without any source, licence or README
> file, and its 2009 start predates the CCR portal's usual coverage. It is therefore very likely
> a compiled redistribution rather than a direct CCR export. If you know where it came from,
> please open an issue: a dataset nobody can trace is a dataset nobody else can reuse.
>
> `stations.csv` also carries `elevation_m`, `topo_complexity`, `coastal_proximity` and
> `valley_factor`, which are **not** CPCB fields. Someone derived them. How, is unrecorded.

**City-level AQI file.** The columns, date range and category labels match
[Air Quality Data in India (2015–2020)](https://www.kaggle.com/datasets/rohanrao/air-quality-data-in-india)
by Rohan Rao on Kaggle (its `city_day.csv`). The copy here is a subset: 22 cities and 25,555 rows
against the original's 26 cities and 29,531 rows, and it ends 2020-04-10 rather than July 2020.
Check the licence on the dataset page before reusing it.

### Known problems in the source data

Measured, not assumed — see `reports/` for the full numbers.

| Problem | Scale | How this project handles it |
|---|---|---|
| Inconsistent headers | **113** different header layouts across 546 files; column counts 4–22 | Normalised to one 22-column schema |
| Placeholder coordinates | **84** stations share `22.6876, 79.3704` — the geographic centre of India | Flagged `is_mappable = False`; kept for time-series training, excluded from the map |
| Agency names instead of cities | ~**106** stations named HSPCB, KSPCB, UPPCB… | Flagged `has_real_city = False`; excluded from city rollups |
| Impossible PM pairs | **118,325** readings where PM2.5 > PM10 | Both values dropped — one sensor is wrong and you cannot tell which |
| Sparse early years | Some Delhi stations fall to 28% PM10 coverage pre-2018 | Model training restricted to 2018 onward |
| Stations stop at different dates | 61 of 546 are more than a day behind the archive's newest hour; one is 8 years behind | `store.cities()` only ranks stations inside a 24-hour comparability window |
| Published AQI above the scale | **538** rows in the city file exceed the CPCB maximum of 500 (highest: 2049) | Excluded from the cross-check |
| Wrong CO unit | Ahmedabad's median CO is 17.12 against ~0.89 everywhere else | That city excluded from the cross-check |


**What was done about the suspect stations**

- **KA06 "Bengaluru East City Corporation"** (mean PM2.5 118, lifetime maximum exactly 1000.0)
  was first found by hand, after it ranked worst in India in a city table. An automated
  outlier check now flags such stations by their distance from their own state's median
  ([`reports/data_quality.md`](reports/data_quality.md)). It is flagged rather than silently
  dropped: one suspect station is not proof.
- **Seven stations' weather sensors disagreed with ERA5** (UP14, WB09, AP08, WB12, UP09, BR08,
  DL38). Sensors are now judged on three tests rather than correlation alone, and proven-bad
  ones are quarantined ([`reports/weather_summary.md`](reports/weather_summary.md)).
- **The terrain features in `stations.csv` are unexplained.** Someone derived them and how is
  unrecorded, so treat them as untrusted inputs to any model.

### Live sources (used at runtime, not for training)

| Source | Role | Licence note |
|---|---|---|
| [CPCB via data.gov.in](https://www.data.gov.in/resource/real-time-air-quality-index-various-locations) | Primary live feed | Free API key |
| [OpenAQ](https://docs.openaq.org/) | Failover live feed | Free API key, 60/min |
| [Open-Meteo](https://open-meteo.com/en/docs/air-quality-api) | Forecast weather covariates | **Non-commercial only** |
| [WAQI](https://aqicn.org/api/) | Optional city cross-check | Attribution required; notify by email before public launch |

This project is non-commercial. Two of the four APIs above would need paid or negotiated
licences if that ever changed.

### Citing this

If the station archive helps you, cite CPCB as the originating authority. For the city file,
cite Rohan Rao's Kaggle dataset as well.

## Planned: telling city stations apart

ERA5 weather is a 25 km grid, so Delhi's 43 stations all receive identical weather and the
model has no way to distinguish a roadside station from a residential one a few kilometres
away. Station-level differences currently have to come from pollutant history alone.

The fix is static per-station context, from free sources:

| Feature | Source | Notes |
|---|---|---|
| Distance to nearest motorway / trunk / primary road | [OpenStreetMap Overpass API](https://overpass-api.de/) | Free, no key, rate-limited. Separates roadside from background stations |
| Distance to industrial land use | OpenStreetMap (`landuse=industrial`) | Same query pass |
| Population density | [GHSL](https://human-settlement.emergency.copernicus.eu/) or [WorldPop](https://www.worldpop.org/) | Free rasters, sampled at each station |
| Built-up fraction within 1 km | GHSL | Proxy for local emissions density |

Static, so they cost one lookup per station and never need refreshing. They would also give the
model something to work with for KA06 and similar suspect stations — a station reading far above
its city average may simply be roadside.

Not yet built. Fire data did not help, so this is the next modelling step: it explains
*why one station differs from its neighbour*, which no current feature can.

## Non-negotiables

1. **Never train on same-hour PM2.5/PM10 to predict AQI.** AQI is a deterministic function
   of those pollutants; such a model learns arithmetic, not air quality.
2. **Never use a random train/test split.** Rolling-origin validation only.
3. **Never publish an AQI from fewer than 3 pollutants**, one of which must be PM2.5 or
   PM10. CPCB requires it; anything else is a fabricated number on a health service.
4. **Always show data age.** Stale readings shown as current are worse than no reading.
