# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repo Is

A **Power BI + presentation** project — not a software codebase. There is no build system, no tests, and no scripts. The artifacts are:

| File | Tool | Notes |
|------|------|-------|
| `road_accidents_project.pbix` | Power BI Desktop | Main national report (287MB, Git LFS) |
| `road_accidents_Israel_Mali.pbix` | Power BI Desktop | Extended/alternative analysis (121MB, Git LFS) |
| `Road_Accidents_Israel_2013-2024.pptx` | PowerPoint | Course final project presentation, Data Analysis + Python Course, Tel Aviv, Nov 2024 |

## Git LFS

The `.pbix` files are tracked via Git LFS. Anyone cloning this repo needs `git lfs` installed:

```bash
git lfs install
git clone https://github.com/NinaGarmash/road_accidents_project.git
```

Without LFS, the `.pbix` files will be cloned as 1KB pointer stubs, not the actual files.

## Ignored Files

Raw source data (not in git — too large):
- `*.csv` — CBS Hebrew-language microdata tables (`involved_hebrew_old.csv`, `markers_hebrew_old.csv`, `vehicles_hebrew_old.csv`, ~500–600MB each)
- `*.xlsx` — Filtered/processed data (`filtered_accidents.xlsx`, 74MB)

## Project Phases

This repo is **Phase 1** of a multi-phase road safety research project:

| Phase | Scope | Period | Status |
|-------|-------|--------|--------|
| **Phase 1** *(this repo)* | All Israel — all vehicle types, national overview | 2013–2023 | ✅ Complete |
| **Phase 2** | Tel Aviv micromobility — benchmarking | 2023–Aug 2024 | ✅ Complete |
| **Phase 3a** | Tel Aviv e-scooters — initial analysis | 2023–Jun 2025 | ✅ Complete |
| **Phase 3b** | Tel Aviv e-scooters — updated with full 2025 data | 2023–2025 | ✅ Complete |
| **Phase 4** | Full integration: CBS + GIS + Surveys + Enforcement; helmet & solo crash deep-dives | ongoing | 🔄 In progress |

## Data

Source: **CBS Israel** (Central Bureau of Statistics) police crash microdata, Hebrew-language raw tables:
- `markers_hebrew` — crash events
- `involved_hebrew` — people involved
- `vehicles_hebrew` — vehicles involved

~1.17M vehicle records, 2013–2023, 23 vehicle categories.
