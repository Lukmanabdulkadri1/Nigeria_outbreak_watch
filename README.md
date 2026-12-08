# Nigeria Outbreak Watch — Cholera & AWD Early-Warning System (Kira Workstation)

An end-to-end, zero-code **Epidemiological Surveillance & Outbreak Early-Warning** project built in **Kira Workstation** covering all **36 Nigerian States + FCT Abuja**. It ingests historical state surveillance records, live weekly state indicators, raw mobile clinic GPS reports, and 90-day national case time-series; enriches raw field clinic coordinates via offline spatial point-in-polygon joins; scores live state-level outbreak probabilities; forecasts 14-day case surges with shaded confidence bands; flags statistical outbreak anomalies; and triggers automated early-warning alerts with dynamic state-name messaging.

---

## Project Architecture

```text
Raw Sources (Bronze — Immutable)
  ├── raw_historical_outbreak_surveillance  (370 labeled past weekly state records)
  ├── raw_live_state_surveillance           (37 live state surveillance rows + bed occupancy)
  ├── raw_clinic_case_reports               (65 raw mobile health clinic GPS reports)
  └── raw_daily_national_cases              (90-day daily suspected cases, lab positivity & beds)
          │
          ▼  Offline Spatial Join (GPS -> Nigeria 36 States & FCT Map Pack)
  gold_clinic_case_reports                  (65 clinic reports tagged with exact Nigerian State)
          │
          ▼  Zero-Code ML Studio (Gold Marts)
  ├── gold_nigeria_outbreak_risk            (Supervised ML live outbreak probability % per state)
  ├── gold_case_forecast_14d                (14-day case surge forecast + 95% confidence bounds)
  └── gold_outbreak_anomaly                 (Statistical outbreak spike detection)
          │
          ▼  Public Health Command Center & Early-Warning Alerts
  ├── Nigeria Outbreak Early Warning Dashboard (KPIs, Dual 37-State Maps, Forecast Cone, Segmented Meter)
  └── 3 Automated Alert Rules (Grouped Clinic Clusters, ML Outbreak Risk, Hospital Bed Strain)
```

---

## Key Capabilities Demonstrated

### 1. Offline Spatial Point-in-Polygon Enrichment (Nigeria 36 States & FCT)
- Used Kira's offline **Nigeria — 36 States & FCT (`ng_states`)** boundary pack to spatially join raw `(lat, lon)` coordinates from `raw_clinic_case_reports` into **`gold_clinic_case_reports`**.
- Automatically tagged all **65** field clinic reports across **10 states** (`Lagos`, `Borno`, `Bayelsa`, `Kano`, `Rivers`, `Jigawa`, `Katsina`, `Ogun`, `Zamfara`, `Kaduna`) with zero external geocoding API calls.

### 2. Live Supervised ML Outbreak Risk Scoring (`gold_nigeria_outbreak_risk`)
- Trained a Random Forest classifier on `raw_historical_outbreak_surveillance` (`outbreak_declared`) using prior-week AWD cases, flood alert level, weekly rainfall, lab positivity rate, safe water access, sanitation score, and geopolitical zone.
- Top epidemiological risk drivers identified: `clinic_awd_cases_prev_wk`, `flood_alert_level`, `weekly_rainfall_mm`, `lab_positivity_pct`, and `safe_water_access_pct`.
- Scored all **37 live Nigerian states** (`raw_live_state_surveillance`) to generate `predicted_positive_prob_pct` (0–100% outbreak risk).

### 3. 14-Day Case Surge Forecast & Anomaly Detection
- **14-Day Case Surge Forecast (`gold_case_forecast_14d`):** Projects daily national suspected cases 14 days forward with upper/lower uncertainty bounds, rendered with a solid historical line, vertical **`Forecast →`** handoff divider, dashed forecast line, and translucent shaded confidence cone.
- **Outbreak Anomaly Detection (`gold_outbreak_anomaly`):** Flags abnormal late-series case surges (`is_anomaly = 1`, `SPIKE`) above expected baseline surveillance counts.

### 4. Public Health Command Center Dashboard
Built in Kira Workstation's interactive Bento dashboard canvas:
- **KPIs:** Total Suspected Cases (`941`) and Peak Hospital Bed Occupancy (`92.1%` with minimalist Hospital Bed icon).
- **ML Outbreak Risk Map (`ML Outbreak_Risk_In_Nigeria`):** 37-state diverging Green → Red choropleth colored by `AVG(predicted_positive_prob_pct)`.
- **Field Clinic Case Clusters Map:** 37-state choropleth colored by `SUM(suspected_cases)` overlaid with all 65 mobile clinic GPS pins.
- **Total Suspected Cases by State (10-Block Segmented Meter):** Horizontal bar segmented meter (`LOW · MED · HIGH`) ranking top affected states (`Lagos: 200`, `Borno: 197`, `Bayelsa: 177`, `Kano: 152`, `Rivers: 99`).
- **14-Day Case Surge Forecast:** Prophet/CDC-style forecast line chart with shaded confidence band.

### 5. Automated Early-Warning Alerts (`config/alerts.yaml`)
1. **Active Cholera Clinic Cluster (`CRITICAL` — Grouped Alert):** `gold_clinic_case_reports` (`rdt_positive == 1`, `GROUP BY State`, `COUNT >= 5`) — dynamic message: `Cholera Cluster Detected in {{State}}! {{breach_count}} state(s) reported 5+ RDT-Positive clinics. Deploy rapid response teams`.
2. **High ML Outbreak Risk (`CRITICAL` — Row Alert):** `gold_nigeria_outbreak_risk` (`predicted_positive_prob_pct >= 75`) — dynamic message: `High Cholera Outbreak Risk (>=75%) predicted for {{state_name}}.`.
3. **Hospital Capacity Strain (`CRITICAL` — Row Alert):** `raw_live_state_surveillance` (`hospital_bed_occupancy_pct >= 85`) — dynamic message: `Isolation ward bed occupancy above 85% in {{state_name}}!!!`.

---

## How to Open in Kira Workstation

1. Launch **Kira Workstation**.
2. Click **Open Existing Folder...** and select this project directory.
3. Explore **Data Viewer** (Bronze & Gold tables), **Dashboards**, **ML Studio**, and **Studio Settings → Alerts & Webhooks**.

---

## Disclaimer
The datasets in this project are synthetic mock epidemiological datasets created to demonstrate and validate Kira Workstation's end-to-end offline geospatial, machine learning, forecasting, dashboarding, and alerting capabilities.

## Dashboard Preview

![Dashboard Preview](assets/dashboard.png)
