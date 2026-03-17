# MedFusion — National Disease Surveillance Dashboard
**MedFusion Hackfest 2026 · RSG-India Telangana Node · Mahindra University, Hyderabad**

---

## ✅ What's New in This Build (Fixed Version)

The frontend is now **fully connected to the FastAPI backend** via live API calls:

| Feature | Before | After |
|---------|--------|-------|
| Stat cards | Hardcoded | Live from `/api/disease/global` (disease.sh) |
| CDC FluView chart | Static numbers | Live ILI% from `/api/fluview/weekly-stats` |
| ECDC chart | Static numbers | Live country data from `/api/ecdc/data` |
| WHO mortality chart | Static | Live from `/api/who/mortality` |
| Country table | Hardcoded | Live from `/api/disease/countries` |
| Alerts page | Static array | Live from `/api/search/alerts` |
| India page | Static IHME | Live from `/api/ihme/india` + `/api/ihme/burden-trend` |
| Sources page | Always "LIVE" | Real status from `/api/search/sources/status` |
| API status badge | None | "⚡ Backend Live" or "📦 Standalone Mode" in navbar |

**Graceful fallback:** All components fall back to structured static data if the backend is offline, so the dashboard works standalone too.

---

## HOW TO RUN (Windows)

### Option 1 — Instant Standalone (No installation)
1. Extract the ZIP
2. Open `frontend/index.html` in Chrome or Edge
3. Dashboard loads immediately with static data

### Option 2 — Full Stack with Live Data (RECOMMENDED)
1. Extract the ZIP
2. Double-click `START_HERE.bat`
3. Choose **option 2**
4. Dashboard opens + Backend API at http://localhost:8000
5. Watch for **"⚡ Backend Live"** badge in the top navbar

**Requirements:** Python 3.10+ with pip

---

## WHAT'S INSIDE

```
MedFusion/
├── START_HERE.bat              ← Run this on Windows
├── README.md                   ← This file
├── ARCHITECTURE.md             ← System architecture document
│
├── frontend/
│   └── index.html              ← Complete Dashboard (live API-connected)
│
└── backend/
    ├── main.py                 ← FastAPI application
    ├── requirements.txt        ← Python dependencies
    └── routers/
        ├── cdc.py              ← CDC Open Data Portal (LIVE)
        ├── disease_sh.py       ← disease.sh REST API (LIVE)
        ├── who.py              ← WHO GHO OData API (LIVE)
        ├── fluview.py          ← CDC FluView RSS Feed (LIVE)
        ├── healthmap.py        ← HealthMap API + Scraping (LIVE)
        ├── promed.py           ← ProMED Mail RSS Feed (LIVE)
        ├── ihme.py             ← IHME GHDx India (CACHED)
        ├── ecdc.py             ← ECDC European Data (LIVE)
        ├── ukgov.py            ← UK Gov Health Statistics (LIVE)
        ├── genomics.py         ← NCBI OMIM + Open Targets
        ├── drugs.py            ← PubChem PUG-REST
        └── search.py           ← Unified search + forecast + alerts
```

---

## ALL 9 REQUIRED DATA SOURCES

| # | Source | URL | Method | Status |
|---|--------|-----|--------|--------|
| 1 | CDC Open Data Portal | data.cdc.gov | REST API | LIVE |
| 2 | disease.sh | disease.sh/v3 | REST API | LIVE |
| 3 | WHO GHO OData | ghoapi.azureedge.net | OData API | LIVE |
| 4 | CDC FluView | cdc.gov/fluview | RSS Feed | LIVE |
| 5 | HealthMap | healthmap.org | API + Scraping | LIVE |
| 6 | ProMED Mail | promedmail.org | RSS Feed | LIVE |
| 7 | IHME GHDx India | ghdx.healthdata.org | CSV + API | CACHED |
| 8 | ECDC | ecdc.europa.eu | REST API | LIVE |
| 9 | UK Gov Health | digital.nhs.uk | API + Scraping | LIVE |

---

## BACKEND API ENDPOINTS

| Endpoint | Description |
|----------|-------------|
| GET /docs | Swagger API documentation |
| GET /api/search?q=dengue | Unified disease intelligence search |
| GET /api/search/forecast?disease=dengue | 7-day ARIMA forecast |
| GET /api/search/alerts | All live alerts combined |
| GET /api/search/heatmap | Geographic heatmap data |
| GET /api/search/sources/status | All 9 sources health check |
| GET /api/cdc/stats | CDC surveillance data |
| GET /api/disease/global | disease.sh global stats |
| GET /api/disease/countries | disease.sh country list |
| GET /api/who/indicators | WHO GHO indicators |
| GET /api/who/mortality | WHO mortality rates |
| GET /api/fluview/alerts | CDC FluView RSS |
| GET /api/fluview/weekly-stats | ILI weekly trend data |
| GET /api/healthmap/alerts | HealthMap outbreak alerts |
| GET /api/promed/feed | ProMED RSS feed |
| GET /api/ihme/india | IHME India disease burden |
| GET /api/ihme/burden-trend | DALY trends 2015–2024 |
| GET /api/ecdc/data | ECDC European data |
| GET /api/ukgov/stats | UK Gov health stats |
| GET /api/genomics/genes?disease=malaria | Gene associations |
| GET /api/drugs/info?disease=dengue | Drug information |

---

**Built for MedFusion Hackfest 2026 · RSG-India Telangana Node · Mahindra University**
**For educational use only. Not for clinical decision-making.**
