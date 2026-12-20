# BuildVision — AI Construction Planning & 3D Layout Studio

Full-stack residential construction planning platform that turns plotted boundaries or floor-plan sketches into calculated areas, parametric room layouts, material/BOQ estimates, PDF reports, and interactive 3D models.

- **Live Frontend:** https://buildvision-chi.vercel.app *(requires a deployed FastAPI backend configured via `VITE_API_BASE_URL`)*

---

## Problem Statement

Early-stage residential construction planning requires switching between surveying tools, CAD drawings, spreadsheet cost estimators, and 3D mockups. BuildVision combines polygon area computation, sketch OCR/processing, rule-based layout generation, regional Bill of Quantities (BOQ) cost estimation, and 3D visualization in one web workflow.

---

## Verified Features (from Source Code)

- **Map-Based Plot Selection (`MapComponent.jsx`, `api/location.py`):** Interactive Leaflet map for marking plot boundary polygons.
- **Geospatial Area & Perimeter Engine (`services/geometry.py`, `schemas/polygon.py`):** Polygon processing using Shapely with metric/imperial area & perimeter calculations and setback handling.
- **Sketch Processing & OCR (`services/sketch_processor.py`, `api/sketch.py`):** OpenCV (`opencv-python-headless`) + Tesseract OCR (`pytesseract`) pipeline for extracting structure from uploaded sketches.
- **Parametric Layout & 3D Visualization (`services/layout.py`, `ThreeDViewer.jsx`, `Blueprint3DWrapper.jsx`):** Room subdivision logic and interactive Three.js / React Three Fiber 3D viewer (plus integrated `blueprint3d` module).
- **Cost Estimation, Regional Rates & PDF BOQ (`services/cost.py`, `services/materials.py`, `services/rates.py`, `services/report.py`, `populate_regional_rates.py`):** Computes material quantities/costs and exports PDF reports with ReportLab.
- **Authentication & Project Persistence (`api/auth.py`, `api/project.py`, `core/models.py`):** FastAPI + SQLAlchemy (SQLite local DB) with bcrypt/JWT authentication (`python-jose`, `passlib`).
- **Dockerized Backend:** Includes `backend/Dockerfile` with Tesseract OCR system dependencies.

---

## Architecture

```text
React + Vite + Tailwind + Three.js / Leaflet (frontend/)
        │
        │ HTTP REST (VITE_API_BASE_URL)
        ▼
FastAPI Backend (backend/)
   ├── api/ (auth, calculation, location, project, sketch)
   ├── services/ (geometry, layout, cost, materials, rates, report, sketch_processor)
   └── SQLAlchemy (SQLite) + OpenCV / Tesseract + Shapely + ReportLab + Groq SDK
```

---

## Local Setup

### Prerequisites
- **Python** 3.10+ (plus **Tesseract OCR** system binary for sketch OCR)
- **Node.js** 18+ and npm
- Optional: Docker (recommended for running backend with Tesseract pre-installed)

### 1. Clone the repository
```bash
git clone https://github.com/vishnumachireddy/BUILDVISION.git
cd BUILDVISION
```

### 2. Backend (`backend/`)
```bash
cd backend
python -m venv .venv

# Windows (PowerShell)
.\.venv\Scripts\Activate.ps1
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
cp ../frontend/.env.example .env  # or set SECRET_KEY and optional GROQ_API_KEY
uvicorn main:app --reload --port 8000
```
- API Docs: `http://localhost:8000/docs`

### 3. Frontend (`frontend/`, separate terminal)
```bash
cd frontend
npm install
# Optional: set VITE_API_BASE_URL=http://localhost:8000 in .env.local
npm run dev
```
- Defaults to `http://localhost:8000` for API calls when `VITE_API_BASE_URL` is unset (`frontend/src/config.ts`).

### Tests
```bash
# From backend/
pytest test_api.py test_boq_rates.py test_layout_engine.py test_parametric_layout.py test_report.py
```
*(Root also contains `test_sketch_processor.py` and `test_subdivision_efficiency.py`.)*

---

## Environment Variables

- **Backend:**
  - `SECRET_KEY` — JWT signing secret *(always override default in production)*.
  - `GROQ_API_KEY` — optional, if using AI-assisted advisory endpoints.
- **Frontend (`frontend/.env.production.example`):**
  - `VITE_API_BASE_URL` — deployed FastAPI backend URL *(no trailing slash)*.

---

## Known Limitations & Roadmap

- [ ] Point live Vercel deployment (`VITE_API_BASE_URL`) to a persistent hosted backend (previous `.env.production` referenced an expired LocalTunnel URL, removed in this branch).
- [ ] Add PostgreSQL configuration and Alembic migrations for multi-user production persistence instead of SQLite.
- [ ] Enforce non-default `SECRET_KEY` in production startup checks.
- [ ] Consolidate legacy `DOCUMENTATION.md` ("ConstructIQ") and `COMPLETED_TODAY.md` into structured docs and add verified app screenshots.
- [ ] Add `.env.example` inside `backend/` documenting all optional keys.

---

## Additional Docs & License

- See [`DOCUMENTATION.md`](DOCUMENTATION.md) for original ConstructIQ geometry/formula notes.
- **License:** MIT License — see [`LICENSE`](LICENSE).
