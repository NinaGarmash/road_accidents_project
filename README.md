# Road Accidents in Israel — National Overview

**E-Scooter Safety Analytics · Phase 1**

> Part of a longitudinal multi-phase research project on micro-mobility safety in Israel.
> Final project, Data Analysis + Python Course, Tel Aviv, November 2024.

---

## Project Roadmap

| Phase | Scope | Period | Status |
|-------|-------|--------|--------|
| **Phase 1** | All Israel — all vehicle types, national overview | 2013–2023 | ✅ Complete · *this repo* |
| **Phase 2** | Tel Aviv micromobility — benchmarking | 2023–Aug 2024 | ✅ Complete |
| **Phase 3a** | Tel Aviv e-scooters — initial analysis | 2023–Jun 2025 | ✅ Complete |
| **Phase 3b** | Tel Aviv e-scooters — updated with full 2025 data | 2023–2025 | ✅ Complete |
| **Phase 4** | Full integration — CBS + GIS + Surveys + Enforcement; helmet & solo crash deep-dives | ongoing | 🔄 In progress |

---

## Phase 1 — What This Report Covers

A national-scope exploratory overview of all road accidents in Israel using **CBS (Central Bureau of Statistics)** police crash microdata. This was the entry point of the research — establishing the national baseline before narrowing focus to Tel Aviv and micro-mobility in later phases.

| Attribute | Value |
|-----------|-------|
| Geography | All Israel |
| Years | 2013–2023 |
| Vehicle records | ~1.17 million |
| Vehicle types | All (23 categories: private cars, buses, trucks, motorcycles, e-scooters, e-bikes, bicycles, etc.) |
| Tool | Power BI Desktop |
| Data source | CBS Israel crash microdata |

---

## Key Findings

- **Private cars** dominate crash volume: ~800K of 1.17M vehicle records
- **Micromobility** (e-scooters + e-bikes + bicycles) represents a growing share, especially post-2020
- **E-scooters**: 5,646 vehicle records nationally across 2013–2023
- **E-bikes**: 15,224 vehicle records nationally
- Data structured as raw CBS Hebrew-language tables: `involved_hebrew`, `vehicles_hebrew`, `markers_hebrew`

---

## Files in This Repo

| File | Description | Download |
|------|-------------|----------|
| `road_accidents_project.pbix` | Main Power BI report — full national analysis | [OneDrive](https://1drv.ms/u/c/52d6cdf6c3e9894b/IQAEHVMZUo-2R4WqD-DR96W3AeHVOiTkaA6UL1c9MdS5veA?e=T6CrCE) |
| `road_accidents_Israel_Mali.pbix` | Power BI report — alternative/extended analysis | [OneDrive](https://1drv.ms/u/c/52d6cdf6c3e9894b/IQDFXWqxm4N9Q4sAtI68tTDtAc4twtaYROc6d5QwpCabZr4?e=V5baEE) |
| `Road_Accidents_Israel_2013-2024.pptx` | Course final project presentation (Data Analysis + Python Course, Tel Aviv, Nov 2024) | [GitHub](https://github.com/NinaGarmash/road_accidents_project/raw/main/Road_Accidents_Israel_2013-2024.pptx) |

---

## Report Pages

| Page | Content |
|------|---------|
| Overview | National crash volume by year, all vehicle types |
| Severity | Fatal / serious / light breakdown, YoY trends |
| Day type analysis | Weekday vs. weekend patterns |
| Vehicle type breakdown | Share of crashes by vehicle category |

---

## Data Source

**CBS Israel** — Central Bureau of Statistics police crash microdata (Hebrew-language raw tables).
Raw files are not included in this repo due to size (hundreds of MB).
