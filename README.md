# Tokyo Tourist Congestion Analysis

Analysis of tourist congestion at Tokyo Metro and Yurikamome stations using ODPT open data, Python and Power BI.

**ODPT Open Data Challenge 2026**

🇪🇸 [Versión en español](README.es.md)

---

## The problem

Tokyo welcomes millions of tourists every year, many of them concentrated in a handful of iconic stations. This project answers one concrete question:

> **When and where can tourists move through Tokyo's metro system without running into severe congestion?**

To answer it, the project combines two variables: **transport supply** (train frequency per hour) and **tourist demand** (points of interest around each station).

---

## Methodology

The core indicator is a **saturation index** that relates a station's tourist load to its service capacity:

```
saturation index = (tourist POIs / trains per hour) x 100
```

- A value **close to 100** indicates a balance between demand and capacity.
- A value **above 100** means tourist demand exceeds the station's service capacity in that time slot: this is the congestion signal the index is designed to surface.

The index is calculated per station, hour (6:00-23:00) and calendar type (weekday / weekend).

---

## Data

| | |
|---|---|
| **Source** | [ODPT API](https://developer.odpt.org) (Open Data for Public Transportation) |
| **Operators** | Tokyo Metro, Yurikamome |
| **Stations** | 11 tourist stations |
| **Records** | 396 (after filtering to tourist hours) |
| **Time window** | 6:00 - 23:00 |
| **Calendars** | Weekday and weekend / holiday |

**Stations analyzed:** Shibuya, Shinjuku, Ueno, Akihabara, Ginza, Asakusa, Meiji-jingumae (Harajuku), Roppongi, Nakameguro, Ikebukuro, Daiba.

Tourist POI counts were manually curated per station. The station labeled "Harajuku" corresponds to the metro stop **Meiji-jingumae (C-03)**, which is the one that actually serves that area on the Tokyo Metro network.

---

## Process

The analysis follows three phases, documented in the notebook:

1. **Extraction** - Requests to the ODPT API to obtain departure timetables for each station, by line and calendar. Each train departure is recorded individually.

2. **Transformation** - Timetables are aggregated into a frequency table (trains per hour), cross-referenced with POI counts, and the saturation index is computed. Data is filtered to tourist hours.

3. **Enrichment** - Station attributes are added: Japanese name (kanji), official station code, line and operator. This prepares the dataset for bilingual visualization and for integrating additional operators.

---

## Dashboard (Power BI)

The interactive dashboard includes:

- **KPIs** - stations analyzed, records, most saturated station, and best time to travel.
- **Heat map** - saturation by station and hour, with bilingual names (kanji + romaji).
- **Station ranking** - ordered by average saturation, with a color scale inspired by the metro lines.
- **Train frequency** - weekday vs. weekend comparison.
- **Filters** - by station type, calendar and station.

The color palette is inspired by the official line colors of Tokyo Metro and Yurikamome.

---

## Tech stack

- **Python** (pandas, requests) - extraction and processing
- **Jupyter Notebook** - analysis environment
- **Power BI** - dashboard and visualization
- **ODPT API** - open data source

---

## How to reproduce

1. Register for free at [developer.odpt.org](https://developer.odpt.org) to get an access token.
2. Store the token as an environment variable:
   ```bash
   export ODPT_ACCESS_TOKEN="your_token_here"
   ```
3. Open the notebook and run it phase by phase.

The notebook does not include tokens for security reasons: it uses environment variables or a default placeholder you must replace.

---

## Roadmap

- [ ] Integrate **JR East (Yamanote Line)** data, available from August 2026. Shared stations will combine both operators' frequency into a single row, since POIs are geographic and do not depend on the operator.
- [ ] Publish the dashboard on Power BI Service.
- [ ] Visual line badges for each station.

---

## Author

**Robin Albarracin** - Data Science Engineering student (AIEP, Chile).
Data analysis applied to tourism and hospitality.

[GitHub](https://github.com/Robinalbarracin18)
