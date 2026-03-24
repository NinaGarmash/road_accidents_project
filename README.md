# Road Accidents in Israel — National Overview

**E-Scooter Safety Analytics · Phase 1 of 4**

> Part of a longitudinal multi-phase research project on micro-mobility safety in Israel.
> Presented at **ISTRC Conference, Technion, January 2026**.

---

## Project Roadmap

| Phase | Scope | Status | Repo |
|-------|-------|--------|------|
| **Phase 1** | National overview — all Israel, all vehicle types, 2013–2024 | ✅ Complete | *this repo* |
| **Phase 2** | Tel Aviv focus — geographic deep-dive into urban crash patterns | 🔄 In progress | — |
| **Phase 3** | Micromobility — e-scooters & e-bikes, national + Tel Aviv | 🔄 In progress | — |
| **Phase 4** | Policy recommendations & safety interventions | 📅 Planned | — |

---

## Phase 1 — What This Report Covers

A national-scope exploratory overview of all road accidents in Israel using **CBS (Central Bureau of Statistics)** police crash microdata. This was the entry point of the research — establishing the national baseline before narrowing focus to Tel Aviv and micro-mobility in later phases.

| Attribute | Value |
|-----------|-------|
| Geography | All Israel |
| Years | 2013–2024 |
| Vehicle records | ~1.17 million |
| Vehicle types | All (23 categories: private cars, buses, trucks, motorcycles, e-scooters, e-bikes, bicycles, etc.) |
| Tool | Power BI Desktop |
| Data source | CBS Israel crash microdata |

---

## Key Findings

- **Private cars** dominate crash volume: ~800K of 1.17M vehicle records
- **Micromobility** (e-scooters + e-bikes + bicycles) represents a growing share, especially post-2020
- **E-scooters**: 5,646 vehicle records nationally across 2013–2024
- **E-bikes**: 15,224 vehicle records nationally
- Data structured as raw CBS Hebrew-language tables: `involved_hebrew`, `vehicles_hebrew`, `markers_hebrew`

---

## Files in This Repo

| File | Description |
|------|-------------|
| `road_accidents_project.pbix` | Main Power BI report — full national analysis |
| `road_accidents_Israel_Mali.pbix` | Power BI report — alternative/extended analysis |
| `Road_Accidents_Israel_2013-2024.pptx` | Conference presentation (ISTRC, Technion, Jan 2026) |

> **Note:** The `.pbix` files are stored via Git LFS due to their size.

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
