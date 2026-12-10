# RELIEF SWARM — Autonomous Emergency Response & Supply Chain Logistics Swarm

RELIEF SWARM is a real-time, map-centric humanitarian disaster logistics and emergency command platform combining:
- **Google Maps Platform** (Maps JS API, Routes API v2, Route Matrix API v2, Geocoding API, Places API)
- **Live Weather Intelligence** (OpenWeather API with caching, retry backoff, and explicit stale-data labeling)
- **Authorised Vehicle GPS Tracking** (Hardware GPS trackers, driver mobile telemetry, secure API, manual admin fallback, and WebSockets)
- **Transactional Warehouse & Inventory Control** (10 supply categories with `BEGIN IMMEDIATE` / `SELECT ... FOR UPDATE` concurrency locking)
- **8-Agent AI Swarm & 11-Step Orchestrator** (Structured JSON pipelines with human-in-the-loop coordinator approval)
- **Strict Live Mode vs. Simulation Mode Isolation**

---

## 1. Architecture Overview

- **Frontend (`frontend/`)**: React 19, TypeScript, Vite, Tailwind CSS v4, WebSocket client, Google Maps JS loader + interactive Coordinate Tactical Viewport fallback when unconfigured.
- **Backend (`backend/`)**: Node.js, Express, WebSockets (`ws`), Zod validation, RBAC JWT authentication, scrypt password hashing, 8 AI agents + central orchestrator.
- **Database**:
  - **Production**: PostgreSQL + PostGIS (`backend/src/db/migrations/001_initial_postgres_postgis.sql`).
  - **Local Zero-Config**: Node.js built-in `node:sqlite` (`backend/src/db/migrations/001_initial_sqlite.sql`) persisted to `backend/data/relief-swarm.db`.

---

## 2. Environment Setup

Copy `.env.example` to `.env` (at root or `backend/.env`):

1. **Google Maps Platform**:
   - Enable **Maps JavaScript API**, **Routes API**, **Geocoding API**, and **Places API (New)** in Google Cloud Console.
   - Set `GOOGLE_MAPS_SERVER_API_KEY` (backend only — never expose in `VITE_*`).
   - Set `VITE_GOOGLE_MAPS_JS_API_KEY` (HTTP-referrer-restricted browser key).
2. **OpenWeather**:
   - Set `OPENWEATHER_API_KEY` on the backend.
3. **AI Reasoning Model (Optional)**:
   - Set `LLM_PROVIDER` (`openai`, `gemini`, `anthropic`, or `openai_compatible`), `LLM_MODEL`, and `LLM_API_KEY`.
   - When unset, agents execute using verified deterministic analytical rules (`reasoningEngine: "deterministic_rules"`).
4. **PostgreSQL + PostGIS (Production)**:
   - Set `DATABASE_CLIENT=postgres` and `DATABASE_URL=postgres://user:pass@host:5432/relief_swarm`.

---

## 3. Installation, Migration & Running Locally

```bash
# Install all dependencies
npm run install:all

# Run database migrations & seed Simulation Mode + RBAC roles
npm run migrate
npm run seed

# Start backend (port 4000) + frontend (port 5173)
npm run dev
```

Or build both and serve the compiled `frontend/dist/index.html` directly from the backend on `http://localhost:4000`:

```bash
npm run build
npm --prefix backend start
```

### Simulation Mode Demo Credentials

| Role | Email | Password |
| :--- | :--- | :--- |
| Emergency Coordinator | `coordinator@reliefswarm.org` | `ReliefCoord!2026` |
| Super Administrator | `admin@reliefswarm.org` | `ReliefAdmin!2026` |
| Warehouse Manager | `warehouse@reliefswarm.org` | `ReliefDepot!2026` |
| Fleet Manager | `fleet@reliefswarm.org` | `ReliefFleet!2026` |
| Driver | `driver1@reliefswarm.org` | `ReliefDriver!2026` |
| Relief Org / Requester | `requester@reliefswarm.org` | `ReliefReq!2026` |
| Read-Only Observer | `observer@reliefswarm.org` | `ReliefObs!2026` |

---

## 4. Testing

```bash
npm test
```

Covers RBAC across 7 roles, duplicate detection, concurrent simultaneous stock reservation race conditions, GPS device token authentication, weather stale-fallback handling, road-closure recalculation, AI agent fault resilience, strict Live vs. Simulation data isolation, and the full 20-step end-to-end relief delivery workflow.

---

## 5. Deployment (GitHub + Vercel + Persistent Backend Host)

Because WebSockets, background schedulers, and persistent SQLite/PostgreSQL connections require a long-running Node.js server:
1. **Backend**: Deploy `backend/` using `backend/Dockerfile` to **Railway**, **Render**, **Fly.io**, or **Google Cloud Run** connected to a managed **PostgreSQL + PostGIS** instance (e.g., Supabase, Neon, or Cloud SQL).
2. **Frontend**: Deploy to **Vercel** using the included `vercel.json`, configuring `VITE_API_BASE_URL` (e.g., `https://api.your-domain.com/api`), `VITE_WS_URL` (`wss://api.your-domain.com/ws`), and `VITE_GOOGLE_MAPS_JS_API_KEY`.
3. **Health Check**: Verify `GET /api/health` returns `200 OK` (`{"status":"healthy"}`).
