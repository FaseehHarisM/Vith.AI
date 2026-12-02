<div align="center">

<a href="https://vith-ai-live.vercel.app">
  <img src="docs/vith-hero.svg" width="100%" alt="VITH.AI — Satellite-Powered Agricultural Decision Support" />
</a>

<br />

<h3><em>"വിത്തുഗുണം പത്തുഗുണം" — Good Seed, Tenfold Yield</em></h3>

<p>
  <strong>A satellite-powered agronomist in your pocket.</strong><br />
  Draw any farm boundary on the map to unlock live Sentinel-2 vegetation health, soil telemetry, deterministic risk alerts, AI crop zoning, and spoken Malayalam guidance — with <strong>zero on-field hardware required</strong>.
</p>

<p>
  <a href="https://vith-ai-live.vercel.app">
    <img src="https://img.shields.io/badge/Launch%20Live%20App-vith--ai--live.vercel.app-7BC75B?style=for-the-badge&logo=vercel&logoColor=050f08" alt="Launch Live App" />
  </a>
  <a href="https://vith-ai-live.vercel.app/app">
    <img src="https://img.shields.io/badge/Open%20Farm%20Map-%2Fapp-15803d?style=for-the-badge&logo=mapbox&logoColor=white" alt="Open Farm Map" />
  </a>
  <a href="https://vith-ai-live.vercel.app/api/keepalive">
    <img src="https://img.shields.io/badge/API%20Health-Online-0d2411?style=for-the-badge&logo=statuspage&logoColor=7BC75B" alt="API Status" />
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/React-18.3-14291c?style=flat-square&logo=react&logoColor=61DAFB" alt="React 18.3" />
  <img src="https://img.shields.io/badge/TypeScript-5.8-14291c?style=flat-square&logo=typescript&logoColor=3178C6" alt="TypeScript 5.8" />
  <img src="https://img.shields.io/badge/Vite-5.4-14291c?style=flat-square&logo=vite&logoColor=646CFF" alt="Vite 5.4" />
  <img src="https://img.shields.io/badge/Mapbox%20GL%20JS-3.21-14291c?style=flat-square&logo=mapbox&logoColor=white" alt="Mapbox GL JS" />
  <img src="https://img.shields.io/badge/Google%20Earth%20Engine-Sentinel--2-14291c?style=flat-square&logo=googleearthengine&logoColor=7BC75B" alt="Google Earth Engine" />
  <img src="https://img.shields.io/badge/Groq%20AI-Crop%20%26%20Chat-14291c?style=flat-square&logo=openai&logoColor=7BC75B" alt="Groq AI" />
  <img src="https://img.shields.io/badge/Edge%20Functions-14%20Routes-14291c?style=flat-square&logo=vercel&logoColor=white" alt="Vercel Edge Functions" />
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-AGPL--3.0-14291c?style=flat-square" alt="AGPL-3.0 License" />
  </a>
</p>

<p>
  <a href="#live-deployment">Live Deployment</a> &nbsp;·&nbsp;
  <a href="#core-capabilities">Capabilities</a> &nbsp;·&nbsp;
  <a href="#suitability-guardrails">Guardrails</a> &nbsp;·&nbsp;
  <a href="#architecture">Architecture</a> &nbsp;·&nbsp;
  <a href="#edge-api-routes">Edge APIs</a> &nbsp;·&nbsp;
  <a href="#run-locally">Run Locally</a>
</p>

</div>

---

## Live Deployment

| Surface | URL | Purpose |
| :--- | :--- | :--- |
| **Landing & Overview** | https://vith-ai-live.vercel.app | Product showcase & entry portal |
| **Interactive Map App** | https://vith-ai-live.vercel.app/app | Satellite polygon drawing, NDVI overlays, AI planner & voice copilot |
| **Edge Healthcheck** | https://vith-ai-live.vercel.app/api/keepalive | Serverless Edge runtime liveness probe |
| **Source Repository** | https://github.com/FaseehHarisM/Vith.AI | Full frontend & Edge API source code |

---

## Problem & Solution

> Smallholder farmers often rely on guesswork because IoT soil probes and private agronomy audits are expensive. Weather swings, hidden water stress, and mismatched crop selection directly reduce yield and income.

**VITH.AI** replaces hardware guesswork with space-grade Earth observation, climate feeds, and accessible vernacular AI:

1. **Draw Any Parcel** — Trace or edit a field boundary anywhere on the interactive Mapbox satellite canvas (`NewFieldDialog`, `FieldEditDialog`).
2. **Scan from Orbit** — Query Google Earth Engine for Sentinel-2 NDVI layers, historical time-series, ESA WorldCover land use, CHIRPS rainfall, and SRTM elevation.
3. **Score & Diagnose** — Compute a deterministic **0–100 Farm Health Score** and **4-axis Risk Radar** (`Water Stress`, `Waterlogging`, `Heat Stress`, `Disease Risk`) combining vegetation, soil, moisture, and climate signals.
4. **Plan & Optimize** — Generate zone-by-zone crop layouts, companion intercropping pairs (e.g., Coconut + Pepper), seasonal rotations, water-saving estimates, and projected economics (`CropPlanningSection`) — backed by a local Agronomy Engine fallback if upstream APIs time out.
5. **Listen & Share** — Converse with the bilingual **English / Malayalam Voice Copilot** (`MalayalamCopilot`) using voice input and speech playback with instant stop control, or export a **PDF / WhatsApp-ready Farm Report Card**.

---

## Core Capabilities

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🛰️ Live Satellite & NDVI Maps</h3>
      <ul>
        <li>Mapbox GL JS satellite mapping with location search autocomplete</li>
        <li>Dynamic Google Earth Engine Sentinel-2 NDVI tile overlays & legend</li>
        <li>Multi-month NDVI time-series chart & temporal scrubber</li>
        <li>Side-by-side multi-field visual & metric comparison</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>📊 Farm Health & Risk Radar</h3>
      <ul>
        <li>Weighted <strong>0–100 Farm Health Score</strong> (NDVI 30% · Moisture 25% · Climate 25% · Soil 20%)</li>
        <li>Real-time <strong>Risk Radar</strong> covering water stress, waterlogging, heat stress, and disease risk</li>
        <li>Switch cleanly between <strong>Farmer View</strong> and <strong>Expert View</strong></li>
        <li>Automatic <strong>Urban Sustainability Mode</strong> when built-up cover reaches ≥ 60%</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🌱 SoilGrids & Micro-Climate</h3>
      <ul>
        <li><strong>ISRIC SoilGrids v2.0</strong> properties across soil depths: pH, SOC, nitrogen, bulk density & CEC</li>
        <li>USDA soil texture breakdown (Sand / Silt / Clay) & water retention curves</li>
        <li><strong>Open-Meteo</strong> live temperature, humidity, wind, rain & 0–7 cm soil moisture</li>
        <li>Live particulate air quality telemetry (<code>PM2.5</code>, <code>PM10</code>, European AQI)</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🧠 AI Crop Planner & Economics</h3>
      <ul>
        <li>Multi-zone field partitioning tailored to parcel soil & climate</li>
        <li>Companion intercropping & seasonal crop rotation roadmaps</li>
        <li>Projected yield, revenue uplift & water-saving indicators</li>
        <li>Resilient local Agronomy Engine fallback for offline/timeout protection</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🎙️ Bilingual Malayalam Copilot</h3>
      <ul>
        <li>Full UI language toggle between <strong>English</strong> and <strong>മലയാളം (Malayalam)</strong></li>
        <li>Context-aware farm Q&A powered by Groq LLM (<code>farm-chat</code>)</li>
        <li>Web Speech voice input & server-proxied MP3 TTS playback (<code>/api/tts</code>)</li>
        <li>Dedicated <strong>Stop</strong> control to halt speech synthesis or audio playback immediately</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>📤 Shareable Reports & Mobile UX</h3>
      <ul>
        <li>One-click <strong>PDF export</strong> (<code>jsPDF</code>) for agricultural officers & banks</li>
        <li>Snapshot <strong>Farm Report Card</strong> capture (<code>html2canvas</code>) for WhatsApp sharing</li>
        <li>Responsive mobile bottom navigation, draw prompts & bottom field sheets</li>
        <li>Installable PWA metadata (<code>site.webmanifest</code> & app icons)</li>
      </ul>
    </td>
  </tr>
</table>

---

## Suitability Guardrails

Before recommending crops, VITH.AI runs automated geospatial & climate suitability checks (`detectEdgeCase` & `NewFieldDialog`) so non-arable regions receive appropriate warnings instead of misleading plans:

| Condition | Data Source | Threshold / Trigger | Behavior |
| :--- | :--- | :--- | :--- |
| **Water Body** | ESA WorldCover (GEE) | `Water >= 80%` | Blocks crop planning (`water` guard) |
| **Extreme Desert** | CHIRPS Rainfall (GEE) / Location | `annual_rainfall_mm < 50` mm or desert keywords | Flags extreme aridity (`desert` guard) |
| **Polar Zone** | Polygon Latitude / Location | `\|avgLat\| > 66°` or polar keywords | Blocks crop planning (`arctic` guard) |
| **High Altitude** | SRTM Elevation (GEE) | `elevation_m > 5000` m | Flags above-treeline conditions |
| **Urban Region** | ESA WorldCover (GEE) | `Built-up >= 60%` | Switches into **Urban Sustainability Analysis** mode |

---

## Architecture

```mermaid
flowchart LR
    U["Farmer / Agronomist Browser"] --> FE["React 18 + Vite Frontend (Mapbox GL JS · Recharts · Tailwind)"]

    FE -->|/api/*| EDGE["Vercel Edge Runtime (14 Functions in api/*.ts)"]

    EDGE -->|JWT RS256 + REST| GEE["Google Earth Engine (Sentinel-2 · ESA WorldCover · CHIRPS · SRTM)"]
    EDGE -->|REST v2.0| SOIL["ISRIC SoilGrids (pH · SOC · Nitrogen · Texture)"]
    EDGE -->|Forecast + AQI| METEO["Open-Meteo API (Weather · Soil Moisture · PM2.5 / AQI)"]
    EDGE -->|Chat Completions| GROQ["Groq AI API (Analysis · Crop Plan · Chat)"]
    EDGE -->|Token + Geocode| MBX["Mapbox Spatial APIs"]
    EDGE -->|Audio Stream| TTS["Google Translate TTS Proxy"]
```

---

## Edge API Routes

All 14 serverless endpoints in [`api/`](api/) run on **Vercel Edge Runtime** locally (via [`local-api-server.mjs`](local-api-server.mjs)) and in production:

<details>
<summary><strong>Click to expand all 14 Edge API endpoints</strong></summary>

| Endpoint | Source | Responsibility |
| :--- | :--- | :--- |
| `POST /api/analyze-field` | [`api/analyze-field.ts`](api/analyze-field.ts) | GEE Sentinel-2 NDVI stats + Groq structured farm / urban JSON & markdown analysis |
| `POST /api/crop-planning` | [`api/crop-planning.ts`](api/crop-planning.ts) | Multi-zone crop layout, companion intercropping, rotation plan & economics |
| `POST /api/farm-chat` | [`api/farm-chat.ts`](api/farm-chat.ts) | Contextual Malayalam / English conversational farm copilot |
| `POST /api/farm-intelligence` | [`api/farm-intelligence.ts`](api/farm-intelligence.ts) | Deterministic 0–100 Farm Health Score, Risk Radar & Open-Meteo telemetry |
| `POST /api/gee-analytics` | [`api/gee-analytics.ts`](api/gee-analytics.ts) | NDVI summary, ESA WorldCover land-use shares, CHIRPS rainfall & SRTM topography |
| `POST /api/gee-ndvi-tiles` | [`api/gee-ndvi-tiles.ts`](api/gee-ndvi-tiles.ts) | Generates Earth Engine Sentinel-2 NDVI heatmap map tile URLs |
| `GET /api/gee-tile-proxy` | [`api/gee-tile-proxy.ts`](api/gee-tile-proxy.ts) | CORS-safe raster tile proxy for Google Earth Engine tiles |
| `GET /api/get-mapbox-token` | [`api/get-mapbox-token.ts`](api/get-mapbox-token.ts) | Exposes configured Mapbox access token to the map client |
| `POST /api/guess-crop` | [`api/guess-crop.ts`](api/guess-crop.ts) | Suggests primary crop or land-use category for newly drawn polygons |
| `GET /api/keepalive` | [`api/keepalive.ts`](api/keepalive.ts) | Liveness check (`{"status":"alive",...}`) |
| `GET/POST /api/mapbox-geocode` | [`api/mapbox-geocode.ts`](api/mapbox-geocode.ts) | Forward & reverse location geocoding via Mapbox |
| `POST /api/ndvi-timeseries` | [`api/ndvi-timeseries.ts`](api/ndvi-timeseries.ts) | Historical Sentinel-2 NDVI vegetation time-series extraction |
| `POST /api/soil-data` | [`api/soil-data.ts`](api/soil-data.ts) | Multi-depth SoilGrids physical/chemical metrics & water retention |
| `GET /api/tts` | [`api/tts.ts`](api/tts.ts) | Bilingual `audio/mpeg` Text-to-Speech proxy for Malayalam & English |

</details>

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React `18.3`, TypeScript `5.8`, Vite `5.4`, React Router `6`, TanStack React Query |
| **UI & Charts** | Tailwind CSS `3.4`, shadcn/ui (Radix Primitives), Lucide Icons, Recharts `2.15` |
| **Mapping & Export** | Mapbox GL JS `3.21`, jsPDF `4.2`, html2canvas `1.4` |
| **Serverless Backend** | Vercel Edge Functions (`api/*.ts`), Hattip Node Adapter (`local-api-server.mjs`) |
| **Geospatial & AI** | Google Earth Engine, ISRIC SoilGrids, Open-Meteo, Groq Chat Completions |
| **Quality & Testing** | Vitest `3.2`, Testing Library, ESLint `9`, TypeScript `--noEmit` |

---

## Run Locally

### 1. Clone & Install

```bash
git clone https://github.com/FaseehHarisM/Vith.AI.git
cd Vith.AI
npm install
```

### 2. Configure Environment Variables

Create a `.env` file in the repository root with your API credentials:

| Variable | Required | Description |
| :--- | :---: | :--- |
| `MAPBOX_TOKEN` | Yes | Mapbox public/API token for server geocoding & client token endpoint |
| `VITE_MAPBOX_TOKEN` | Yes | Client-bundled Mapbox GL JS map rendering token |
| `GEE_PROJECT_ID` | Yes | Google Cloud project ID enabled for Google Earth Engine |
| `GEE_SERVICE_ACCOUNT_JSON` | Yes | Service account JSON string used to mint Earth Engine RS256 OAuth tokens |
| `GROQ_API_KEY` | Yes | Groq API key (`gsk_...`) for farm analysis, crop planning & chat |
| `GROQ_MODEL` | Optional | Override Groq model (defaults to `openai/gpt-oss-120b` in Edge functions) |

### 3. Start Local API Server & Frontend

Vite runs on port `8080` and proxies `/api` requests to the local Edge router on port `3001` (`vite.config.ts`). Open two terminals:

```bash
# Terminal 1 — Start local Edge API server on :3001
npx tsx local-api-server.mjs

# Terminal 2 — Start Vite dev server on :8080
npm run dev
```

Open **http://localhost:8080** in your browser.

### 4. Build & Verify

```bash
npx tsc --noEmit   # Frontend TypeScript check
npm run lint       # ESLint check
npm test           # Run Vitest unit tests
npm run build      # Production Vite build -> dist/
```

---

## Project Structure

```text
Vith.AI/
├── api/                        # 14 Vercel Edge Functions (NDVI, Soil, Weather, Groq AI, TTS)
├── docs/
│   └── vith-hero.svg           # Vector hero banner for repository README
├── public/                     # Static icons, PWA webmanifest & favicon
├── scripts/
│   └── gen-vercel-api.mjs      # Code generator syncing Supabase functions -> Vercel Edge APIs
├── src/
│   ├── components/             # MapView, FieldDetailView, CropPlanningSection, MalayalamCopilot, WeatherView
│   ├── data/                   # Field models, crop database & sample regions
│   ├── hooks/                  # Mobile & toast utilities
│   ├── integrations/           # Supabase client integration
│   ├── lib/                    # Bilingual EN/ML dictionary, backend fetchers, retry & cache helpers
│   ├── pages/                  # Landing (/), Workspace (/app) & NotFound (*)
│   └── test/                   # Vitest test suite
├── supabase/                   # Upstream Deno Edge functions & SQL migrations
├── local-api-server.mjs        # Local Node/Hattip runner for api/*.ts during development
├── vercel.json                 # Vercel framework, build, SPA rewrites & cache headers
└── vite.config.ts              # Vite + /api proxy configuration
```

---

<div align="center">

Built for **AI Conclave 2026** · Empowering **Farmers · Krishi Bhavan · FPOs · KAU / KVK · Agricultural Officers**

Licensed under the [GNU Affero General Public License v3.0](LICENSE)

<br />

<a href="https://vith-ai-live.vercel.app"><strong>Visit VITH.AI Live → vith-ai-live.vercel.app</strong></a>

</div>
