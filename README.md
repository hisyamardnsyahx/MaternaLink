<div align="center">

# MaternaLink

**End-to-end maternal health operations platform for Puskesmas ANC intake, AI-assisted medicine demand forecasting, predictive LPLPO planning, and equitable IFK distribution.**

[![NestJS](https://img.shields.io/badge/NestJS-10.4-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)](https://nestjs.com/)
[![Next.js](https://img.shields.io/badge/Next.js-15-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Prisma](https://img.shields.io/badge/Prisma-5.22-2D3748?style=for-the-badge&logo=prisma&logoColor=white)](https://www.prisma.io/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![FastAPI](https://img.shields.io/badge/Speech_STT-FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)

<p>
  <a href="#overview">Overview</a> •
  <a href="#key-capabilities">Features</a> •
  <a href="#architecture">Architecture</a> •
  <a href="#quick-start">Quick Start</a> •
  <a href="#environment-variables">Configuration</a> •
  <a href="#api-reference">API Reference</a> •
  <a href="#production-deployment">Deployment</a> •
  <a href="#contributing">Contributing</a>
</p>

</div>

---

## UI Preview

![MaternaLink sign-in screen](docs/screenshots/homepage.png)

---

## Overview

**MaternaLink** unifies maternal healthcare facility operations across **Puskesmas** (community health centers) and **IFK** (district pharmacy warehouses) into a single operational loop—from patient registration and voice-assisted antenatal care (ANC) examination to AI-driven demand forecasting, predictive LPLPO generation, and weather-aware medicine distribution.

### Services & Endpoints

| Service | Local Development | Production Host Port | Purpose |
|---|---|:---:|---|
| **Web Dashboard** | `http://localhost:3000` | `41873` | Next.js multi-role dashboard (Bidan, IFK, Super Admin) |
| **REST API** | `http://localhost:3001/api` | `41874` | NestJS backend, auth, Prisma ORM, AI & STT orchestration |
| **Swagger Docs** | `http://localhost:3001/api/docs` | `/api/docs` | Interactive OpenAPI documentation |
| **Speech STT** | `http://localhost:8002` | `41875` | Local Python/FastAPI speech-to-text transcription service |
| **PostgreSQL** | `localhost:55432` | internal | Primary relational database |
| **Hosted AI API** | `https://azrilfahmiardi-maternalink-ai.hf.space` | external | Layer 0 extraction, Layer 1 forecast, Layer 2 allocation |

---

## Key Capabilities

### Clinical & ANC Operations (`BIDAN_PUSKESMAS`)
- **Patient Intake & Queue Management**: Dynamic patient registration fields, pregnancy risk profiling, daily queue tracking, and structured ANC examination records.
- **Voice-to-Text Examination**: In-browser audio recording proxied to the local `speech-stt` service to transcribe anamnesis and pre-fill draft clinical fields.
- **Monthly Clinical & Stock Inputs**: Upsert workflows for diagnosis counts, maternal symptoms, facility context, stock levels, and raw anamnesis transcripts.

### AI Forecasting & Predictive LPLPO
- **Hybrid Demand Forecasting**: Integrates with the hosted MaternaLink AI API (Layer 0–2) with automatic deterministic fallback when offline or when remote calls time out.
- **Async Workflow Jobs**: Long-running forecast, LPLPO, and IFK allocation pipelines execute asynchronously with state polling.
- **Predictive LPLPO**: Automatically generates medicine requisition rows and days-of-stock metrics from forecast outputs.

### IFK Distribution & Risk Monitoring (`IFK_ADMIN`)
- **Interactive Recommendation Review**: Drag-and-drop priority reordering, quantity adjustment with audit reasons, approval/rejection, and revision requests.
- **Route & Cold-Chain Simulation**: Integrates Open-Meteo weather forecasts with facility coordinates and Leaflet maps to simulate route disruptions and cold-chain alerts.
- **Shipment Tracking**: End-to-end delivery status timeline and decision history audit trail.

### Administration & Platform (`SUPER_ADMIN`)
- **Master Data Management**: Full CRUD for health centers, medicines, clinical conditions, symptoms, facility readiness profiles, and user accounts, plus automated AI master-data sync.
- **Role-Based Access Control**: HMAC-signed `maternalink_session` HTTP cookie authentication with Next.js middleware and NestJS role guards.
- **Localization & Offline Readiness**: English/Indonesian (`next-intl`) UI & localized medicine naming, plus Progressive Web App (PWA) manifest and service worker support.

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Monorepo** | pnpm Workspaces (`pnpm@10.11.0`, Node.js `>= 20`) |
| **Backend API** | NestJS 10, TypeScript 5, Prisma 5, Swagger / OpenAPI, class-validator |
| **Database** | PostgreSQL 16 |
| **Frontend Web** | Next.js 15, React 18, Ant Design 6, `next-intl`, Leaflet & `leaflet.heat`, PWA Service Worker |
| **Speech Service** | Python 3.12, FastAPI, Uvicorn, FFmpeg |
| **Auth & Security** | HMAC-signed `maternalink_session` cookie, NestJS Auth/Roles Guards, Next.js middleware |
| **Testing & CI** | Jest, Supertest, GitHub Actions (CI build checks + VPS deployment) |
| **Containers** | Docker Compose (local), Podman Compose + GHCR + Caddy reverse proxy (production) |

---

## Architecture

### Runtime Architecture

```mermaid
flowchart LR
  Browser["Browser (PWA / Web)"] --> Web["Next.js Web App"]
  Web -->|"/api/* rewrite in production"| API["NestJS REST API"]
  Swagger["Swagger / API Client"] --> API
  API --> Prisma["Prisma ORM"]
  Prisma --> DB[("PostgreSQL 16")]
  API --> AI["Hosted MaternaLink AI\n(Layers 0, 1, 2)"]
  API --> STT["Speech STT Service\n(FastAPI)"]
  API --> Weather["Open-Meteo API"]
```

### Operational Flow

```mermaid
flowchart LR
  A["Master Data\n(Puskesmas, Medicine, Conditions)"] --> B["Clinical & Stock Inputs\n(ANC, Voice STT, Monthly Stock)"]
  B --> C["Demand Forecast\n(Hosted AI or Local Fallback)"]
  C --> D["Predictive LPLPO"]
  D --> E["IFK Allocation Recommendations"]
  E --> F["Review, Reorder & Approve"]
  F --> G["Shipment Tracking & Weather Risk Alerts"]
```

<details>
<summary><strong>Database ERD & Prisma Schema Diagrams</strong> (click to expand)</summary>

#### Entity-Relationship Diagram

```mermaid
erDiagram
  PUSKESMAS ||--o{ DIAGNOSIS_PERIODE : records
  PUSKESMAS ||--o{ GEJALA_PERIODE : records
  PUSKESMAS ||--o{ ANAMNESIS_RAW : records
  PUSKESMAS ||--o{ KONTEKS_PERIODE : contextualizes
  PUSKESMAS ||--o{ STOK_PUSKESMAS : stocks
  PUSKESMAS ||--o{ FORECAST_RUN : forecasts
  PUSKESMAS ||--o{ LPLPO_PREDIKTIF : requests
  PUSKESMAS ||--o{ ALLOCATION_PLAN : receives
  PUSKESMAS ||--o{ ALERT : triggers
  PUSKESMAS ||--o{ USER_ACCOUNT : owns
  PUSKESMAS ||--o{ PATIENT : registers
  PATIENT ||--o{ PREGNANCY : has
  PATIENT ||--o{ PATIENT_QUEUE : queues
  PATIENT ||--o{ EXAMINATION : examines
  OBAT ||--o{ KONDISI_OBAT : treats
  KONDISI ||--o{ KONDISI_OBAT : requires
  GEJALA ||--o{ GEJALA_KONDISI : indicates
  KONDISI ||--o{ GEJALA_KONDISI : suggested_by
  KONDISI ||--o{ DIAGNOSIS_PERIODE : diagnosed
  GEJALA ||--o{ GEJALA_PERIODE : reported
  OBAT ||--o{ STOK_PUSKESMAS : stocked
  FORECAST_RUN ||--o{ PREDIKSI_STOK : produces
  OBAT ||--o{ PREDIKSI_STOK : predicted
  KONDISI ||--o{ PREDIKSI_STOK : explains
  PREDIKSI_STOK ||--o{ LPLPO_PREDIKTIF : feeds
  OBAT ||--o{ LPLPO_PREDIKTIF : requested
  OBAT ||--o{ LOG_REKONSILIASI : evaluated
  ALLOCATION_PLAN ||--o{ ALLOCATION_PLAN_ITEM : contains
  OBAT ||--o{ ALLOCATION_PLAN_ITEM : allocates
  DISTRIBUTION_RECOMMENDATION ||--o{ DISTRIBUTION_RECOMMENDATION_ITEM : contains
  DISTRIBUTION_RECOMMENDATION ||--o{ SHIPMENT_TRACKING_EVENT : tracks
```

#### Prisma Schema Overview

```mermaid
classDiagram
  class Puskesmas {
    String id
    String nama
    String kecamatan
    PuskesmasType tipe
    Boolean coldChainReady
    Int skorAksesibilitas
    RainyAccess rainyAccess
  }
  class Obat {
    String id
    String nama
    MedicineCategory kategori
    MedicineType tipe
    Boolean perluColdChain
    String satuan
  }
  class Kondisi {
    String id
    String nama
    String deskripsi
  }
  class Gejala {
    String id
    String nama
    String deskripsi
  }
  class DiagnosisPeriode {
    Int id
    String puskesmasId
    String kondisiId
    DateTime periode
    Int jumlahKasus
  }
  class GejalaPeriode {
    Int id
    String puskesmasId
    String gejalaId
    DateTime periode
    Int jumlah
  }
  class AnamnesisRaw {
    Int id
    String puskesmasId
    DateTime periode
    String transkrip
    Json gejalaExtracted
  }
  class KonteksPeriode {
    Int id
    String puskesmasId
    DateTime periode
    Season season
    Int accessScore
    Boolean routeDisrupted
  }
  class StokPuskesmas {
    Int id
    String puskesmasId
    String obatId
    DateTime periode
    Int stokSaatIni
    Int konsumsiPeriode
  }
  class ForecastRun {
    Int id
    String puskesmasId
    DateTime periode
    ForecastStatus status
    Confidence confidence
  }
  class PrediksiStok {
    Int id
    Int forecastRunId
    String obatId
    Int kebutuhanObat
    Int totalRekomendasi
    Int stokSaatIni
  }
  class LplpoPrediktif {
    Int id
    Int prediksiStokId
    String puskesmasId
    String obatId
    Int jumlahDiminta
    Float daysOfStock
  }
  class AllocationPlan {
    Int id
    String puskesmasId
    DateTime periode
    AllocationStatus status
  }
  class AllocationPlanItem {
    Int id
    Int allocationPlanId
    String obatId
    Int jumlah
  }
  class Alert {
    Int id
    String puskesmasId
    AlertType type
    AlertSeverity severity
    Boolean resolved
  }
  class User {
    String id
    String username
    UserRole role
    Boolean active
  }
  class AiWorkflowJob {
    String id
    AiWorkflowKind kind
    AiWorkflowStatus status
    String puskesmasId
    DateTime periode
  }
  class Patient {
    String id
    String nik
    String fullName
    DateTime? dateOfBirth
  }
  class Pregnancy {
    String id
    String patientId
    Int? gestationalAge
    PregnancyRiskLevel riskLevel
  }
  class PatientQueue {
    String id
    String patientId
    QueueStatus status
    DateTime queuedAt
  }
  class Examination {
    String id
    String patientId
    ExaminationSource source
    Json? diagnosis
    Json? symptoms
    Json? medication
  }
  class DistributionRecommendation {
    String id
    RecommendationStatus status
    RecommendationSource source
    RecommendationUrgency urgency
  }
  class DistributionRecommendationItem {
    String id
    String recommendationId
    String obatId
    Int aiQuantity
    Int finalQuantity
  }
  class ShipmentTrackingEvent {
    String id
    String recommendationId
    TrackingStatus status
  }

  Puskesmas "1" --> "many" DiagnosisPeriode
  Puskesmas "1" --> "many" GejalaPeriode
  Puskesmas "1" --> "many" AnamnesisRaw
  Puskesmas "1" --> "many" KonteksPeriode
  Puskesmas "1" --> "many" StokPuskesmas
  Puskesmas "1" --> "many" ForecastRun
  Puskesmas "1" --> "many" LplpoPrediktif
  Puskesmas "1" --> "many" AllocationPlan
  Puskesmas "1" --> "many" Alert
  Puskesmas "1" --> "many" User
  Puskesmas "1" --> "many" Patient
  Patient "1" --> "many" Pregnancy
  Patient "1" --> "many" PatientQueue
  Patient "1" --> "many" Examination
  Obat "1" --> "many" StokPuskesmas
  ForecastRun "1" --> "many" PrediksiStok
  PrediksiStok "1" --> "1" LplpoPrediktif
  AllocationPlan "1" --> "many" AllocationPlanItem
  DistributionRecommendation "1" --> "many" DistributionRecommendationItem
  DistributionRecommendation "1" --> "many" ShipmentTrackingEvent
```

</details>

---

## Repository Structure

```text
.
├── .github/
│   ├── ISSUE_TEMPLATE/          # Bug report & feature request templates
│   ├── workflows/
│   │   ├── ci.yml               # PR & push build/syntax checks
│   │   └── deploy-vps.yml       # GHCR build & Podman VPS deployment
│   └── pull_request_template.md
├── apps/
│   ├── api/                     # NestJS REST API, Prisma schema, migrations, seed & e2e tests
│   └── web/                     # Next.js 15 dashboard, i18n, PWA assets & UI components
├── services/
│   └── speech-stt/              # Python FastAPI speech-to-text microservice
├── Dockerfile                   # Multi-stage API Docker build
├── docker-compose.yml           # Local full-stack development environment
├── podman-compose.prod.yml      # Production container composition
├── .env.example                 # Root shared environment template
├── package.json                 # Root workspace scripts & engine constraints
├── pnpm-workspace.yaml
├── CONTRIBUTING.md
└── SECURITY.md
```

---

## Quick Start

### Option 1: Docker Compose (Recommended)

**Prerequisites:** Docker Desktop

```bash
docker compose up --build
```

This starts PostgreSQL (`55432`), API (`3001`), Web (`3000`), and Speech STT (`8002`), runs Prisma migrations automatically, and seeds demo data (`RUN_SEED=true`).

```bash
# Stop containers
docker compose down

# Reset database volume and rebuild cleanly
docker compose down -v && docker compose up --build
```

### Option 2: Local Development

**Prerequisites:** Node.js `>= 20`, pnpm `10.11.0`, Docker Desktop (for PostgreSQL)

1. **Install dependencies:**

   ```bash
   pnpm install
   ```

2. **Create environment files from templates:**

   ```bash
   # macOS / Linux / Git Bash
   cp .env.example .env
   cp apps/api/.env.example apps/api/.env
   cp apps/web/.env.example apps/web/.env
   ```

   ```powershell
   # Windows PowerShell
   Copy-Item .env.example .env
   Copy-Item apps/api/.env.example apps/api/.env
   Copy-Item apps/web/.env.example apps/web/.env
   ```

3. **Start PostgreSQL and prepare the database:**

   ```bash
   docker compose up -d postgres
   pnpm run prisma:generate
   pnpm run prisma:deploy
   pnpm run prisma:seed
   ```

4. **Start API and Web dev servers:**

   ```bash
   pnpm run dev
   ```

   Or run individually: `pnpm run dev:api` and `pnpm run dev:web`.

---

## Demo Accounts & Walkthrough

All seeded demo users use the password **`password123`**:

| Username | Role | Landing Route |
|---|---|---|
| `admin` | `SUPER_ADMIN` | `/admin` |
| `bidan` | `BIDAN_PUSKESMAS` | `/dashboard` |
| `ifk` | `IFK_ADMIN` | `/ifk` |

### Suggested Walkthrough
1. Sign in as `admin` to review users, health centers, medicines, and facility profiles under `/admin`.
2. Sign in as `bidan` to register a patient (`/patients/new/manual`), call them from `/queue`, record an ANC examination (`/queue/examination`), run the AI workflow (`/forecast-calendar`), and inspect predictive LPLPO rows (`/medicine-needs`).
3. Sign in as `ifk` to review allocation recommendations (`/ifk/recommendations`), drag-and-drop priorities, adjust quantities with reasons, approve/reject or request revisions, and track shipment events.

---

## Environment Variables

Process environment variables take precedence over `.env` files. The API also reads shared values from the root `.env`. Never commit real secrets.

### API (`apps/api/.env`)

| Variable | Required | Default | Description |
|---|:---:|---|---|
| `DATABASE_URL` | Yes | `postgresql://maternalink:maternalink@localhost:55432/maternalink?schema=public` | Prisma PostgreSQL connection string |
| `JWT_SECRET` | Prod | dev fallback | Secret key used to sign `maternalink_session` cookies |
| `PORT` | No | `3001` | NestJS HTTP port |
| `RUN_SEED` | No | `true` | Runs Prisma seed on container startup when `true` |
| `WEB_ORIGIN` | No | `http://localhost:3000` | Allowed CORS origin for credentialed requests |
| `SESSION_COOKIE_SECURE` | No | `false` | Set `true` only when served over HTTPS |
| `AI_MODE` | No | `remote` | `remote` calls hosted AI API; `fallback` uses local deterministic logic |
| `AI_SERVICE_BASE_URL` | No | `https://azrilfahmiardi-maternalink-ai.hf.space` | Hosted MaternaLink AI base URL |
| `AI_SERVICE_TIMEOUT_MS` | No | `30000` | Timeout (ms) for health, Layer 0, and Layer 1 calls |
| `AI_LAYER2_TIMEOUT_MS` | No | `600000` | Timeout (ms) for Layer 2 allocation calls |
| `AI_MASTER_AUTO_SYNC` | No | `true` | Enables automatic AI master-data sync on startup/interval |
| `AI_MASTER_SYNC_INTERVAL_MS` | No | `86400000` | Master-data sync interval (ms) |
| `OPEN_METEO_FORECAST_URL` | No | `https://api.open-meteo.com/v1/forecast` | Weather forecast API for route risk simulation |
| `OPEN_METEO_TIMEOUT_MS` | No | `7000` | Open-Meteo request timeout (ms) |
| `SPEECH_STT_SERVICE_URL` | No | `http://localhost:8002` | Local Python speech-to-text service URL |
| `SPEECH_STT_TIMEOUT_MS` | No | `600000` | Transcription request timeout (ms) |

### Web (`apps/web/.env`)

| Variable | Required | Default | Description |
|---|:---:|---|---|
| `NEXT_PUBLIC_API_BASE_URL` | No | `http://localhost:3001/api` (dev) / `/api` (prod) | Browser-facing API base URL |
| `API_INTERNAL_BASE_URL` | No | `http://localhost:3001/api` (dev) / `http://api:3001/api` (prod) | Server-side Next.js rewrite target for `/api/:path*` |
| `JWT_SECRET` | Prod | dev fallback | Must match API `JWT_SECRET` for middleware cookie verification |

---

## Hosted AI & Speech STT Integration

- **Backend-Only AI Calls**: The NestJS API communicates with the hosted MaternaLink AI service (`GET /health`, `POST /api/v1/layer0/extract`, `POST /api/v1/layer1/forecast`, `POST /api/v1/layer2/allocate`). The browser never calls Hugging Face directly.
- **Resilient Fallbacks**: If `AI_MODE` is not `remote`, or if the remote forecast endpoint fails/times out, Layer 1 forecasting falls back to a deterministic local engine.
- **Async Layer 2 Jobs**: `/api/workflow/demo/run` and `/api/workflow/ai/run` execute asynchronously; poll `/api/workflow/demo/state` or `/api/workflow/ai/state` for progress.
- **Voice Examination STT**: Audio captured via `MediaRecorder` is uploaded to `POST /api/speech/transcribe` and proxied to `services/speech-stt` (`STT_MODEL_SIZE=base`).
  > **Note:** Browsers restrict `getUserMedia` microphone access to secure origins (`https://...` or `localhost`). Use HTTPS in production for voice recording.

---

## Web Routes

| Area | Routes |
|---|---|
| **Auth** | `/login` |
| **Super Admin** | `/admin`, `/admin/users`, `/admin/health-centers`, `/admin/medicines`, `/admin/facility-profiles` |
| **Puskesmas / Bidan** | `/dashboard`, `/patients`, `/patients/[id]`, `/patients/new`, `/patients/new/manual`, `/queue`, `/queue/examination`, `/forecast-calendar`, `/medicine-needs`, `/medicine-needs/[medicine]`, `/deliveries` |
| **IFK Warehouse** | `/ifk`, `/ifk/recommendations`, `/ifk/clinics`, `/ifk/environment`, `/ifk/decision-history` |

---

## API Reference

All endpoints are mounted under the `/api` global prefix. Full interactive schemas are available at `/api/docs`.

<details>
<summary><strong>Master Data Endpoints</strong></summary>

| Method | Endpoint | Description |
|---|---|---|
| `GET` / `POST` | `/api/master/puskesmas` | List or create puskesmas master data |
| `PATCH` / `DELETE` | `/api/master/puskesmas/:id` | Update or delete puskesmas |
| `GET` / `POST` | `/api/master/obat` | List or create medicine master data |
| `PATCH` / `DELETE` | `/api/master/obat/:id` | Update or delete medicine |
| `GET` | `/api/master/kondisi` | List clinical conditions |
| `GET` | `/api/master/gejala` | List maternal symptoms |
| `POST` | `/api/master/ai/sync` | Sync master data from hosted AI service |
| `GET` | `/api/master/ai/sync/status` | Get latest AI master-data sync status |

</details>

<details>
<summary><strong>Auth, Patients, Queue, Examinations & Speech Endpoints</strong></summary>

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/auth/login` | Authenticate and set `maternalink_session` cookie |
| `POST` | `/api/auth/logout` | Clear session cookie |
| `GET` | `/api/auth/me` | Return authenticated user profile |
| `GET` / `POST` | `/api/auth/users` | List or create user accounts |
| `PATCH` / `DELETE` | `/api/auth/users/:id` | Update or deactivate user account |
| `GET` / `POST` | `/api/patients` | List or register patient + pregnancy profile |
| `GET` / `PATCH` / `DELETE` | `/api/patients/:id` | Read, update, or delete patient |
| `GET` / `POST` | `/api/queue` | List queue entries or enqueue patient |
| `GET` | `/api/queue/today` | List today's queue |
| `PATCH` | `/api/queue/:id/status` | Update queue status |
| `DELETE` | `/api/queue/:id` | Remove queue entry |
| `GET` / `POST` | `/api/examinations` | List or create ANC examination |
| `POST` | `/api/examinations/ai/draft` | Generate draft examination fields from transcript |
| `GET` / `PATCH` / `DELETE` | `/api/examinations/:id` | Read, update, or delete examination |
| `POST` | `/api/speech/transcribe` | Transcribe uploaded audio via `speech-stt` |

</details>

<details>
<summary><strong>Monthly Inputs Endpoints</strong></summary>

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/inputs/diagnosis` | Upsert monthly diagnosis counts |
| `POST` | `/api/inputs/gejala` | Upsert monthly symptom counts |
| `POST` | `/api/inputs/konteks` | Upsert monthly puskesmas context |
| `POST` | `/api/inputs/stok` | Upsert monthly medicine stock |
| `POST` | `/api/inputs/anamnesis` | Store raw anamnesis transcript |

</details>

<details>
<summary><strong>Forecast, Workflow, LPLPO & Distribution Endpoints</strong></summary>

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/forecast/run` | Run deterministic stock forecast |
| `POST` | `/api/forecast/ai/run` | Run hosted AI forecast with automatic fallback |
| `GET` | `/api/forecast/calendar` | Get forecast calendar workflow state |
| `GET` | `/api/forecast/runs` | List forecast runs |
| `GET` | `/api/forecast/runs/:id/results` | Get forecast result rows |
| `POST` / `GET` | `/api/workflow/demo/run` · `/state` | Start or poll default AI demo workflow |
| `POST` / `GET` | `/api/workflow/ai/run` · `/state` | Start or poll scoped AI workflow |
| `POST` / `GET` | `/api/lplpo/generate` · `/api/lplpo` | Generate or list predictive LPLPO rows |
| `GET` | `/api/distribution/ifk/dashboard` | IFK operational summary |
| `GET` | `/api/distribution/ifk/facilities` | IFK facility delivery context |
| `GET` | `/api/distribution/ifk/environment` | IFK weather and route-risk context |
| `GET` | `/api/distribution/ifk/decision-history` | IFK approval/rejection audit history |
| `GET` | `/api/distribution/recommendations` | List allocation recommendations |
| `GET` | `/api/distribution/recommendations/:id` | Get recommendation detail |
| `POST` | `/api/distribution/requests` | Submit medicine request |
| `POST` | `/api/distribution/ifk/ai-allocation` | Generate AI allocation recommendation |
| `PATCH` | `/api/distribution/recommendations/reorder` | Reorder recommendation priorities |
| `PATCH` | `/api/distribution/recommendations/:id/items/:itemId` | Edit item quantity and justification |
| `PATCH` | `/api/distribution/recommendations/:id/approve` | Approve recommendation |
| `PATCH` | `/api/distribution/recommendations/:id/reject` | Reject recommendation |
| `POST` | `/api/distribution/recommendations/:id/rerequest` | Request revision |
| `GET` / `POST` | `/api/distribution/recommendations/:id/tracking` · `/events` | List or append shipment tracking events |
| `GET` | `/api/distribution/alerts` | List distribution alerts |
| `GET` / `POST` | `/api/distribution/plans` | List or create allocation plans |
| `GET` / `PATCH` / `DELETE` | `/api/distribution/plans/:id` | Read, update, or delete allocation plan |
| `POST` | `/api/distribution/plans/:id/simulate` | Simulate route and cold-chain risk |

</details>

---

## Scripts & Testing

| Command | Description |
|---|---|
| `pnpm run dev` | Run API and Web dev servers in parallel |
| `pnpm run dev:api` | Run NestJS API in watch mode |
| `pnpm run dev:web` | Run Next.js dashboard on port `3000` |
| `pnpm run build` | Build API and Web production bundles |
| `pnpm run build:api` | Build API only |
| `pnpm run build:web` | Build Web only |
| `pnpm run lint:web` | Run Next.js ESLint checks |
| `pnpm run start:api` | Start compiled API from `dist` |
| `pnpm run test:e2e` | Run API end-to-end tests (requires reachable seeded PostgreSQL) |
| `pnpm run prisma:generate` | Generate Prisma Client |
| `pnpm run prisma:migrate` | Create/apply Prisma development migration |
| `pnpm run prisma:deploy` | Apply existing Prisma migrations |
| `pnpm run prisma:seed` | Seed demo database records |

---

## Production Deployment

Pushes to `main` trigger [`.github/workflows/deploy-vps.yml`](.github/workflows/deploy-vps.yml), which:

1. Builds and pushes `api`, `web`, and `speech-stt` images to **GitHub Container Registry (GHCR)** tagged with the commit SHA and `latest`.
2. Connects to the VPS over SSH, pulls the commit-tagged images, and runs `podman-compose.prod.yml` (`web` on `41873`, `api` on `41874`, `speech-stt` on `41875`).
3. Reloads the Caddy reverse proxy to route `/` to Web (`127.0.0.1:41873`) and `/api/*` to API (`127.0.0.1:41874`) over HTTPS.

Production requires `POSTGRES_PASSWORD`, `DATABASE_URL`, and `JWT_SECRET`, with `NEXT_PUBLIC_API_BASE_URL=/api`, `WEB_ORIGIN` aligned to the public HTTPS domain, and `SESSION_COOKIE_SECURE=true`.

---

## Troubleshooting

- **API cannot connect to PostgreSQL**: Verify the container with `docker compose ps postgres`, ensure port `55432` is active, and re-run `pnpm run prisma:deploy && pnpm run prisma:seed`.
- **Web cannot reach API**: Confirm `apps/web/.env` sets `NEXT_PUBLIC_API_BASE_URL=http://localhost:3001/api` and restart `pnpm run dev:web`.
- **Stale local Docker state**: Reset volumes and rebuild via `docker compose down -v && docker compose up --build`.

---

## Contributing & Security

- Read [CONTRIBUTING.md](CONTRIBUTING.md) for local setup, commit conventions, and PR guidelines.
- Read [SECURITY.md](SECURITY.md) for vulnerability reporting and deployment hardening practices.
