# Mobile Air Sensing Platform (Hong Kong, ECF Project 138/2023)

Live platform: **https://cloudstargarden.github.io/**

Citywide road-level estimates (Section B 2.2): **https://cloudstargarden.github.io/#citywide**

Companion code, validation tables, and report repository: **https://github.com/CloudStarGarden/hk-mobile-air-quality**

## Overview

This static web platform hosts four views: **Road Map**, **Sensor Fleet**, **District Dashboard**, and **Citywide Estimates**.

- **Citywide Estimates (`#citywide`)** presents the Section B 2.2 territory-wide surface road-link concentration fields across **97 surveyed hours (January to April 2026)** and **36,336 above-ground surface road links** (`198` underground links kept separate) for all five monitored pollutants: **PM₂.₅, PM₁₀, NO₂, O₃, and CO**.
  - **PM₂.₅, PM₁₀, NO₂, and O₃** default to two-stage calibrated models driven by strictly general-station EPD regional priors (zero roadside station inputs in spatial features) and local road-environment predictors, with an optional same-hour mobile-assisted PM fusion toggle.
  - **CO** displays a zero-parameter general-station `12 km` IDW reference field, while de-drifted mobile CO is kept separately for relative exhaust-plume screening.
- **Road Map**, **Sensor Fleet**, and **District Dashboard** preserve the read-only snapshot interface of the original mobile sensing platform prototype (including labelled demonstration records).

## Display Units and Reference Conditions

- Gases (`NO₂`, `O₃`, `CO`) are displayed in **ppb** (and `CO₂` in **ppm**); particulate matter (`PM₂.₅`, `PM₁₀`) is displayed in **µg/m³**.
- Compressed hourly source arrays (`citywide/data/hours/*.json.gz`) store mass concentrations (`µg/m³`) under EPD standard reference conditions (`293 K, 101.325 kPa`); the browser frontend (`view-units.js`) handles display conversion and CSV export formatting.

## Local Preview and Deployment

GitHub Pages serves directly from the `main` branch root (with `.nojekyll` enabled). No Node.js backend is required for the static read-only views.

To preview locally:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000/` or `http://localhost:8000/#citywide` in a browser (HTTP serving is required for Web Workers and gzipped data assets).

Map rendering uses MapLibre GL JS 5.17.0, HKSAR Lands Department imagery, and OpenFreeMap basemaps (no Mapbox token required).
