<div align="center">


<br/>

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-CC0000?style=for-the-badge&logo=microsoft&logoColor=white)
![Power Query](https://img.shields.io/badge/Power%20Query-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Pages](https://img.shields.io/badge/Dashboard%20Pages-5-1a1a2e?style=for-the-badge)
![Flights](https://img.shields.io/badge/Total%20Flights-3%2C000%2C000-CC0000?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=for-the-badge)

<br/>

> **A 5-page interactive Power BI report analyzing 3 million US domestic flights (2019–2023), delivering insights across airline performance, cancellation causes, route maps, drill-through detail, and 6-month forecasting.**
>
> 📦 *Dataset: [Flight Delay and Cancellation Dataset 2019–2023](https://www.kaggle.com/datasets/patrickzel/flight-delay-and-cancellation-dataset-2019-2023) — Patrick Zelazko · US Bureau of Transportation Statistics (BTS) via Kaggle*

<br/>

</div>

---

## 🏆 Executive Summary

<div align="center">

| ✈️ Total Flights | ❌ Total Cancelled | 📉 Cancellation Rate | 🕐 Avg Arrival Delay | 🛫 Avg Dep Delay |
|:---:|:---:|:---:|:---:|:---:|
| **3,000,000** | **79,140** | **2.64%** | **4 min** | **10 min** |

| ✅ On-Time Rate | 🎯 80% Target | ⚠️ Flights Above Min Delay | 🔴 Top Cancel Cause | 📅 Data Period |
|:---:|:---:|:---:|:---:|:---:|
| **82.3%** | **80.0%** | **533,863** | **Weather (36.36%)** | **2019 – 2023** |

</div>

---

## 📋 Table of Contents

- [📸 Dashboard Preview](#-dashboard-preview)
- [🗂️ Report Pages](#️-report-pages)
- [📐 Data Model & DAX Measures](#-data-model--dax-measures)
- [🔢 Key Data Tables](#-key-data-tables)
- [🎛️ Filters & Slicers](#️-filters--slicers)
- [💡 Key Insights](#-key-insights)
- [🛠️ Tech Stack](#️-tech-stack)
- [📁 File Structure](#-file-structure)

---

## 📸 Dashboard Preview

<table>
  <tr>
    <td align="center" width="33%"><b>🏠 Overview</b></td>
    <td align="center" width="33%"><b>✈️ Airline Performance</b></td>
    <td align="center" width="33%"><b>🗺️ Route & Airport Map</b></td>
  </tr>
  <tr>
    <td><img src="screenshots/ss_pg1.png" width="100%"/></td>
    <td><img src="screenshots/ss_pg2.png" width="100%"/></td>
    <td><img src="screenshots/ss_pg3.png" width="100%"/></td>
  </tr>
  <tr>
    <td align="center"><b>🔍 Drill-Through Detail</b></td>
    <td align="center"><b>📈 Trends & Forecast</b></td>
    <td align="center"><b></b></td>
  </tr>
  <tr>
    <td><img src="screenshots/ss_pg4.png" width="100%"/></td>
    <td><img src="screenshots/ss_pg5.png" width="100%"/></td>
    <td align="center"><i>5 interactive pages<br/>cross-filtered slicers<br/>drill-through navigation</i></td>
  </tr>
</table>

---

## 🗂️ Report Pages

### `PAGE 01` &nbsp; Overview

![Overview](screenshots/ss_pg1.png)

> The mission control dashboard — top-level KPIs, cancellation breakdown by cause, outcome distribution, and an on-time rate gauge vs. the 80% target.

**KPI Cards**

| Metric | Value | Description |
|--------|-------|-------------|
| ✈️ Total Flights | `3,000,000` | All domestic flights in dataset |
| ❌ Cancellation Rate | `2.64%` | % of all flights cancelled |
| 🕐 Avg Arrival Delay | `4 min` | Mean arrival delay across all flights |
| 🛫 Avg Dep Delay | `10 min` | Mean departure delay across all flights |

**Visual Components**
- 🍩 **Donut Chart** — Flight Cancellations by Cause (Weather · Security · Carrier · National)
- 🍩 **Donut Chart** — Flight Outcome Distribution (On Time · Delayed · Cancelled · Diverted)
- 📊 **Gauge Chart** — Overall On-Time Rate vs 80% Target (`82.3%` achieved)
- 📊 **Bar Chart** — Airline Comparison (dynamic metric selector)

**Cancellation Causes Breakdown**

```
🌧️  Weather      ████████████████████░░░░░░░░░░░░░░  28,772  (36.36%)
🔒  Security     █████████████████░░░░░░░░░░░░░░░░░  24,417  (30.85%)
✈️  Carrier      ██████████████░░░░░░░░░░░░░░░░░░░░  19,476  (24.62%)
🏛️  National     █████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░   6,475  ( 8.18%)
```

**Flight Outcome Distribution**

```
🟢  On Time      ████████████████████████████████░░  79.95%
🟠  Delayed      ████████░░░░░░░░░░░░░░░░░░░░░░░░░░  17.18%
⚫  Cancelled    █░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░   2.64%
⚪  Diverted     ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  (< 1%)
```

---

### `PAGE 02` &nbsp; Airline Performance

![Airline Performance](screenshots/ss_pg2.png)

> Ranks all carriers by cancellations, departure delays, and on-time rates. Includes a heatmap showing cancellation volatility by year.

**Visual Components**
- 📊 **Horizontal Bar** — Top 10 Airlines by Cancellation Count
- 📊 **Horizontal Bar** — Top 10 Airlines by Average Departure Delay (Min)
- 🌡️ **Heatmap Matrix** — Airline Cancellation Rate % by Year (2019–2023)
- 📋 **Ranked Table** — Airline Summary (Total Flights · Cancellation Rate % · On-Time Rate %)

**Top 10 by Cancellation Count**

| Rank | Airline | Cancellations |
|------|---------|--------------|
| 🥇 1 | WN (Southwest) | 19,500 |
| 🥈 2 | AA (American) | 10,900 |
| 🥉 3 | OO (SkyWest) | 7,700 |
| 4 | DL (Delta) | 6,000 |
| 5 | UA (United) | 5,500 |
| 6 | YX (Midwest) | 4,600 |
| 7 | MQ (Envoy) | 3,600 |
| 8 | OH (PSA) | 3,300 |
| 9 | B6 (JetBlue) | 3,000 |
| 10 | 9E (Endeavor) | 2,400 |

**Top 10 by Avg Departure Delay (Min)**

| Rank | Airline | Avg Delay |
|------|---------|-----------|
| 🥇 1 | B6 (JetBlue) | 18 min |
| 🥈 2 | AA (American) | 13 min |
| 🥉 3 | UA (United) | 11 min |
| 4 | WN (Southwest) | 11 min |
| 5 | OO (SkyWest) | 9 min |
| 6 | DL (Delta) | 8 min |
| 7 | OH (PSA) | 8 min |
| 8 | MQ (Envoy) | 7 min |
| 9 | 9E (Endeavor) | 6 min |
| 10 | YX (Midwest) | 6 min |

**Airline On-Time Performance Ranking**

| Airline | Total Flights | Cancel Rate % | On-Time Rate % | Status |
|---------|--------------|--------------|----------------|--------|
| 9E | 112,463 | 2.13% | 87.4% | 🟢 |
| QX | 20,634 | 1.81% | 86.2% | 🟢 |
| DL | 395,239 | 1.51% | 86.1% | 🟢 |
| YX | 143,107 | 3.25% | 84.7% | 🟡 |
| OO | 343,737 | 2.25% | 84.7% | 🟢 |
| HA | 32,114 | 1.21% | 84.5% | 🟢 |
| MQ | 121,256 | 3.00% | 83.3% | 🟡 |
| OH | 107,050 | 3.08% | 83.3% | 🟡 |
| AS | 100,467 | 1.93% | 82.6% | 🟢 |

<details>
<summary><b>🌡️ Cancellation Rate Heatmap (2019–2023)</b></summary>

| Airline | 2019 | 2020 | 2021 | 2022 | 2023 |
|---------|------|------|------|------|------|
| 9E | 1.71% | 3.12% | 0.34% | 3.54% | 2.50% |
| AA | 2.10% | 6.07% | 2.32% | 2.98% | 1.48% |
| AS | 1.08% | 4.00% | 1.63% | 2.54% | 1.01% |
| B6 | 1.31% | 5.19% | 1.63% | 3.80% | 2.54% |
| DL | 0.18% | 4.99% | 0.51% | 1.61% | 1.47% |
| EV | 4.62% | **8.00%** | — | — | — |
| F9 | 1.56% | 5.14% | 1.33% | 2.85% | 2.94% |
| G4 | 0.44% | **14.84%** 🔴 | 3.26% | 3.27% | 0.86% |

> 🔴 G4 peaked at **14.84%** in 2020 — the clear COVID-era outlier. Most airlines saw 3–8% cancellation spikes in 2020 due to the pandemic.

</details>

---

### `PAGE 03` &nbsp; Route & Airport Map

![Route & Airport Map](screenshots/ss_pg3.png)

> Geospatial view of the entire US domestic network — bubble size = flight volume, color intensity = cancellation rate by state.

**Visual Components**
- 🗺️ **Bubble Map** — US Departure Airports: Flight Volume & Avg Delay (Microsoft Bing)
- 🌍 **Choropleth Map** — US State Cancellation Rate (heat-shaded by intensity)

**Top Destination Airports by Volume**

| Airport | Code | Flights |
|---------|------|---------|
| Hartsfield-Jackson Atlanta | ATL | ~150,000+ |
| Dallas/Fort Worth | DFW | ~130,000+ |
| Chicago O'Hare | ORD | ~125,000+ |
| Denver | DEN | ~120,000+ |
| Charlotte Douglas | CLT | ~100,000+ |

> 📌 **Map insight:** The East Coast and major Midwest hubs show the densest bubble clusters, while Southern states show higher cancellation rate shading (red intensity) on the choropleth.

---

### `PAGE 04` &nbsp; Drill-Through Detail

![Drill-Through Detail](screenshots/ss_pg4.png)

> A dedicated drill-through page accessible by right-clicking any airline on the Airline Performance page. Shows granular row-level flight data, monthly cancellation breakdown, and on-time trend line.

**KPI Cards**

| Metric | Value |
|--------|-------|
| ✈️ Total Flights (Drilled) | `576,470` |
| ❌ Cancellation Rate | `3.38%` |

**Visual Components**
- 🍩 **Donut Chart** — Cancellation Reason (Security 35.73% · Weather 31.47% · Carrier 28.24%)
- 📊 **Bar Chart** — Total Cancelled by Flight Month
- 📈 **Line Chart** — On-Time Rate by Flight Year (trend + trendline)
- 📋 **Detail Table** — Row-level: Year · Month · Day · ORIGIN · DEST · Dep_Delay · ARR_DELAY

**On-Time Rate Trend (Drill-Through Context)**

```
2019  ████████████████████░░░  83.1%
2020  ████████████████████████  94.1%  ← COVID low-volume = fewer delays
2021  ████████████████████░░░░  78.3%
2022  ███████████████████░░░░░  76.6%
2023  ███████████████████░░░░░  77.1%
```

**Monthly Cancellations (sample)**

| Month | Cancelled |
|-------|-----------|
| January | 1,700 |
| February | 1,600 |
| March | 3,100 |
| April | 5,900 |

---

### `PAGE 05` &nbsp; Trends & Forecast

![Trends & Forecast](screenshots/ss_pg5.png)

> Time-series analysis of monthly flight volume and departure delays from 2019–2023, with a built-in 6-month Power BI forecast.

**KPI Card**

| Metric | Value |
|--------|-------|
| ⚠️ Flights Above Min Delay | `533,863` |

**Visual Components**
- 📈 **Line + Forecast Chart** — Total Monthly Flight Volume with 6-Month Forecast band
- 📈 **Multi-line Chart** — Monthly Flight Volume by Year (2019–2023) overlay
- 📈 **Multi-line Chart** — Monthly Avg Departure Delay (Min) by Year overlay

**Monthly Flight Volume Highlights**

| Period | Volume | Note |
|--------|--------|------|
| Peak months | 62K–67K | Summer 2022–2023 |
| COVID trough | 19K | Mid-2020 |
| Recovery | 36K–39K | Late 2021 |
| Forecast | ~0.22M/month | 6-month projection stabilizes |

**Departure Delay Trend (Monthly Avg, Min)**

| Year | Range | Peak Month |
|------|-------|-----------|
| 2019 | 6–14 min | Summer |
| 2020 | -3–14 min | Low (COVID) |
| 2021 | 0–16 min | Rising |
| 2022 | 7–21 min | Summer spike |
| 2023 | 3–18 min | Late year |

---

## 📐 Data Model & DAX Measures

### 🗃️ Source Table

```
Table: flights_sample_3m
Source: US Bureau of Transportation Statistics (BTS) via Kaggle
Rows: ~3,000,000 flight records
Period: January 2019 – December 2023
```

**Key Columns**

| Column | Type | Description |
|--------|------|-------------|
| `FLIGHT_YEAR` | Integer | Year of the flight (2019–2023) |
| `FLIGHT_MONTH` | Integer | Month number (1–12) |
| `DAY_OF_MONTH` | Integer | Day of month |
| `AIRLINE_CODE` | Text | IATA carrier code (WN, AA, DL…) |
| `ORIGIN` | Text | Departure airport IATA code |
| `DEST` | Text | Arrival airport IATA code |
| `DEP_DELAY` | Decimal | Departure delay in minutes |
| `ARR_DELAY` | Decimal | Arrival delay in minutes |
| `CANCELLED` | Binary | 1 = cancelled, 0 = not |
| `CANCELLATION_CODE` | Text | A=Carrier, B=Weather, C=NAS, D=Security |
| `DIVERTED` | Binary | 1 = diverted flight |
| `Delay_Status` | Calculated | On Time / Delayed / Cancelled / Diverted |

---

### 🧮 DAX Measures

#### ✈️ Flight Volume & Status

```dax
-- Total number of flights
Total Flights =
    COUNT(flights_sample_3m[FLIGHT_YEAR])

-- Total cancelled flights
Total Cancelled =
    CALCULATE(
        COUNT(flights_sample_3m[CANCELLED]),
        flights_sample_3m[CANCELLED] = 1
    )

-- Cancellation Rate as a percentage
Cancellation Rate% =
    DIVIDE(
        CALCULATE(COUNT(flights_sample_3m[CANCELLED]),
            flights_sample_3m[CANCELLED] = 1),
        COUNT(flights_sample_3m[FLIGHT_YEAR]),
        0
    )

-- On-Time Rate: flights with no delay, no cancellation, no diversion
On_Time_Rate% =
    DIVIDE(
        CALCULATE(COUNT(flights_sample_3m[Delay_Status]),
            flights_sample_3m[Delay_Status] = "On Time"),
        COUNT(flights_sample_3m[Delay_Status]),
        0
    )

-- Average arrival delay in minutes
Avg Arrival Delay (Min) =
    AVERAGE(flights_sample_3m[ARR_DELAY])

-- Average departure delay in minutes
Avg Dep Delay (Min) =
    AVERAGE(flights_sample_3m[DEP_DELAY])

```

#### ❌ Cancellation Analysis

```dax

-- Cancellation rate per airline (used in heatmap)
Cancellation_Rate% =
    DIVIDE(
        CALCULATE(COUNT(flights_sample_3m[CANCELLED]),
            flights_sample_3m[CANCELLED] = 1),
        COUNT(flights_sample_3m[FLIGHT_YEAR]),
        0
    )
```

#### 🔖 Calculated Column

```dax
-- Delay Status classification (calculated column)
Delay_Status =
    IF(
        flights_sample_3m[CANCELLED] = 1, "Cancelled",
        IF(
            flights_sample_3m[DIVERTED] = 1, "Diverted",
            IF(
                flights_sample_3m[ARR_DELAY] > 0, "Delayed",
                "On Time"
            )
        )
    )
```

---

## 🔢 Key Data Tables

<details>
<summary><b>✈️ Airline Performance Summary</b></summary>

| Airline | Total Flights | Cancel Rate % | On-Time Rate % |
|---------|--------------|--------------|----------------|
| DL (Delta) | 395,239 | 1.51% | 86.1% |
| OO (SkyWest) | 343,737 | 2.25% | 84.7% |
| YX (Midwest) | 143,107 | 3.25% | 84.7% |
| MQ (Envoy) | 121,256 | 3.00% | 83.3% |
| 9E (Endeavor) | 112,463 | 2.13% | 87.4% |
| OH (PSA) | 107,050 | 3.08% | 83.3% |
| AS (Alaska) | 100,467 | 1.93% | 82.6% |
| QX (Horizon) | 20,634 | 1.81% | 86.2% |
| HA (Hawaiian) | 32,114 | 1.21% | 84.5% |

</details>

<details>
<summary><b>🗺️ Top Destination Airports</b></summary>

| Code | Airport | City | Flights (est.) |
|------|---------|------|---------------|
| ATL | Hartsfield-Jackson | Atlanta, GA | ~150,000+ |
| DFW | Dallas/Fort Worth Int'l | Dallas, TX | ~130,000+ |
| ORD | O'Hare Int'l | Chicago, IL | ~125,000+ |
| DEN | Denver Int'l | Denver, CO | ~120,000+ |
| CLT | Charlotte Douglas | Charlotte, NC | ~100,000+ |

</details>

<details>
<summary><b>📅 On-Time Rate by Year (Drill-Through)</b></summary>

| Year | On-Time Rate | Context |
|------|-------------|---------|
| 2019 | 83.1% | Pre-pandemic baseline |
| 2020 | 94.1% | COVID — drastically reduced volume |
| 2021 | 78.3% | Recovery volatility |
| 2022 | 76.6% | Lowest — demand surge, staff shortages |
| 2023 | 77.1% | Slight improvement |

</details>

<details>
<summary><b>📉 Monthly Cancellations Breakdown</b></summary>

| Month | Cancellations | Note |
|-------|--------------|------|
| January | 1,700 | Winter weather |
| February | 1,600 | Winter weather |
| March | 3,100 | Spring storms |
| April | 5,900 | Peak spring season |

</details>

---

## 🎛️ Filters & Slicers

```
┌──────────────────────────────────────────────────────────────────────┐
│  GLOBAL SLICERS (Pages 1, 2, 3, 5)                                  │
│                                                                      │
│  📅 Flight Year    [ 2019 ][ 2020 ][ 2021 ][ 2022 ][ 2023 ][ All ] │
│                                                                      │
│  ✈️  Airline Code   [ All ] ▾  (dropdown — all IATA codes)           │
│                                                                      │
│  🚦 Delay Status   ☐ Cancelled  ☐ Delayed  ☐ Diverted  ☐ On Time   │
│                                                                      │
│  📊 Metric Selector [ All ] ▾  (dynamic measure switcher)           │
│                                                                      │
├──────────────────────────────────────────────────────────────────────┤
│  PAGE 5 — TRENDS ONLY                                                │
│                                                                      │
│  📆 Flight Month    [1] ————————————————————————— [12]              │
│                                                                      │
│  ⏱️  Min Delay Min  [ 15 ] ▾  (minimum delay threshold for KPI)     │
└──────────────────────────────────────────────────────────────────────┘
```

> All slicers **cross-filter** every visual on the page. The **Drill-Through Detail** page is accessed via right-click → Drill Through on the Airline Performance page.

---

## 💡 Key Insights

<table>
<tr>
<td width="40px" align="center">🌧️</td>
<td><b>Weather is the #1 Cancellation Driver</b><br/>Weather accounts for <strong>36.36%</strong> of all cancellations (28,772 flights), surpassing Security (30.85%) and Carrier-caused (24.62%). Operational planning around seasonal weather windows offers the highest ROI for reduction.</td>
</tr>
<tr>
<td align="center">📉</td>
<td><b>COVID Paradox — Best On-Time Year was 2020</b><br/>Despite the pandemic crisis, 2020 posted the <strong>highest on-time rate at 94.1%</strong> due to drastically reduced flight volumes. Post-recovery years (2021–2023) show consistent degradation to 76–78%, signaling structural capacity-demand imbalances.</td>
</tr>
<tr>
<td align="center">✈️</td>
<td><b>Southwest Leads Cancellations, JetBlue Leads Delays</b><br/>WN (Southwest) tops absolute cancellation count at <strong>19,500</strong>, while B6 (JetBlue) leads average departure delay at <strong>18 minutes</strong>. Delta (DL) stands out as the best large carrier — highest volume (395K flights), lowest cancel rate (1.51%), strong on-time rate (86.1%).</td>
</tr>
<tr>
<td align="center">🗺️</td>
<td><b>ATL, DFW, ORD Dominate Route Volume</b><br/>Atlanta (ATL), Dallas/Fort Worth (DFW), and Chicago O'Hare (ORD) collectively handle the largest share of domestic traffic. Network disruptions at any of these hubs propagate delays system-wide.</td>
</tr>
<tr>
<td align="center">📈</td>
<td><b>Flight Volume Stabilizing at ~0.22M/Month</b><br/>The 6-month forecast shows monthly volume leveling at approximately <strong>220,000 flights</strong>, down from pre-COVID peaks of 290,000+. The forecast band widens over time, reflecting post-pandemic uncertainty.</td>
</tr>
<tr>
<td align="center">🌡️</td>
<td><b>G4 Had a 14.84% Cancellation Rate in 2020</b><br/>Allegiant Air (G4) recorded a <strong>14.84% cancellation rate in 2020</strong> — the highest single-year rate in the heatmap, nearly 3× the next-worst performer (EV at 8.0%). This reflects Allegiant's leisure-focused, thin-margin model being disproportionately hit by COVID.</td>
</tr>
<tr>
<td align="center">⏱️</td>
<td><b>Departure Delays Peak in Summer</b><br/>Monthly Avg Departure Delay charts show a consistent summer surge across all years (June–August), peaking at <strong>21 minutes in summer 2022</strong>. Winter months drop to near-zero or even negative values, as less air traffic allows catch-up time.</td>
</tr>
</table>

---

## 🛠️ Tech Stack

<div align="center">

![Power BI](https://img.shields.io/badge/Microsoft%20Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX%20Language-CC0000?style=for-the-badge&logo=microsoft&logoColor=white)
![Power Query](https://img.shields.io/badge/Power%20Query%20%2F%20M-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)

</div>

| Layer | Technology | Purpose |
|-------|-----------|---------|
| 📊 Visualization | Microsoft Power BI Desktop | 5-page interactive dashboard |
| 🧮 Calculations | DAX (Data Analysis Expressions) | All KPIs, rates, drill-through, forecasting |
| 🔄 Data Prep | Power Query (M Language) | Column types, Delay_Status classification |
| 🗺️ Maps | Microsoft Bing Maps | Bubble map + choropleth map |
| 📅 Forecasting | Power BI Built-in Analytics | 6-month auto-forecast with confidence bands |
| 🗃️ Data Source | [Kaggle — Patrick Zelazko](https://www.kaggle.com/datasets/patrickzel/flight-delay-and-cancellation-dataset-2019-2023) (US BTS) | 3M flight records, 2019–2023 |

---

## 🎨 Design System

| Token | Value | Usage |
|-------|-------|-------|
| Primary Red | `#CC0000` | Header bar, nav buttons, chart fills |
| White | `#FFFFFF` | Card backgrounds, text on red |
| Light Red/Pink | `#F4CCCC` | Heatmap low values, hover states |
| Dark Red | `#8B0000` | Heatmap high values |
| Sidebar | `#8B0000` (deep red) | Left navigation panel |
| Font | `Segoe UI` | All text (Power BI default) |
| Forecast Band | `#D3D3D3` (gray) | Confidence interval shading |
| Gauge Target | `80.0%` marker | Red needle on gauge |

---

## 🗃️ Dataset

<div align="center">

[![Kaggle Dataset](https://img.shields.io/badge/Kaggle-Flight%20Delay%20%26%20Cancellation%202019--2023-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/datasets/patrickzel/flight-delay-and-cancellation-dataset-2019-2023)

</div>

| Field | Detail |
|-------|--------|
| 📌 **Source** | [Flight Delay and Cancellation Dataset 2019–2023](https://www.kaggle.com/datasets/patrickzel/flight-delay-and-cancellation-dataset-2019-2023) |
| 👤 **Author** | Patrick Zelazko |
| 🏛️ **Origin** | US Bureau of Transportation Statistics (BTS) |
| 📅 **Period** | January 2019 – December 2023 |
| ✈️ **Records** | ~3,000,000 domestic flight records |
| 📂 **Table Name** | `flights_sample_3m` |

---

## 📁 File Structure

```
📦 Flight-Delay-Cancellation-Analytics/
├── 📊 Flight_delay_and_cancellation_dataset.pbix   ← Power BI source (editable)
├── 📄 Flight_delay_and_cancellation.pdf            ← Static export (5 pages)
├── 🖼️  ss_pg1.png                                   ← Overview screenshot
├── 🖼️  ss_pg2.png                                   ← Airline Performance screenshot
├── 🖼️  ss_pg3.png                                   ← Route & Airport Map screenshot
├── 🖼️  ss_pg4.png                                   ← Drill-Through Detail screenshot
├── 🖼️  ss_pg5.png                                   ← Trends & Forecast screenshot
└── 📝 README.md                                    ← This file
```

---

<div align="center">

**✈️ Built with Microsoft Power BI · DAX · Power Query · US BTS Data**

*Flight Delays & Cancellations 2019–2023 · Red & White Skill Education · v1.0*

![Made with Power BI](https://img.shields.io/badge/Made%20with-Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
[![Dataset](https://img.shields.io/badge/Dataset-Kaggle%20%7C%20Patrick%20Zelazko-20BEFF?style=flat-square&logo=kaggle&logoColor=white)](https://www.kaggle.com/datasets/patrickzel/flight-delay-and-cancellation-dataset-2019-2023)
![Last Updated](https://img.shields.io/badge/Last%20Updated-July%202026-CC0000?style=flat-square)

</div>

![Footer](https://capsule-render.vercel.app/api?type=waving&color=CC0000&height=120&section=footer&animation=fadeIn)
