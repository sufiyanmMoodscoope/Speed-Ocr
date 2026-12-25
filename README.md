<div align="center">

# ⚡ SPEED·OCR

### AI-Powered Vehicle Speed Estimation, ANPR & Real-Time Enforcement Console

[![Live Demo](https://img.shields.io/badge/Live%20Demo-ocrspeed.demo.moodscope.in-F59E0B?style=for-the-badge&logo=googlechrome&logoColor=white)](https://ocrspeed.demo.moodscope.in/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React%2019-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io/)
[![YOLOv8](https://img.shields.io/badge/YOLOv8-111F68?style=for-the-badge&logo=yolo&logoColor=white)](https://github.com/ultralytics/ultralytics)

<br />

<img src="docs/media/dashboard.png" alt="Speed OCR Enforcement Console Dashboard" width="100%" />

<br />

**[🌐 Try the Live Demo](https://ocrspeed.demo.moodscope.in/)** &nbsp;·&nbsp; **[🎥 Watch Detection Clip](docs/media/detection-demo.mp4)** &nbsp;·&nbsp; **[📐 Architecture](#architecture)** &nbsp;·&nbsp; **[🚀 Quick Start](#quick-start)** &nbsp;·&nbsp; **[📡 API Reference](#api-reference)**

</div>

> **Live Demo Credentials** — Open [`ocrspeed.demo.moodscope.in`](https://ocrspeed.demo.moodscope.in/) and click **Use Demo Creds** (or sign in with `speedocr` / `speedocr@1234`).

---

## What We're Building

**Speed OCR** is an end-to-end traffic monitoring and enforcement platform that turns standard RTSP surveillance cameras into automated speed and license plate capture stations. It combines a multi-camera computer-vision pipeline (**YOLOv8**, **homography / dual-gate speed estimation**, and **ANPR OCR**) with a **FastAPI** backend, **Redis** live frame streaming, **PostgreSQL** persistence, and a **React** enforcement console.

---

## 🎥 Live Detection Video

Real annotated output from the Speed OCR pipeline showing the **yellow ROI polygon**, **pink dual speed-gate lines (`Gate A` / `Gate B`)**, and **green vehicle tracking bounding box** capturing a passing SUV (`MH40CX6277`):

<div align="center">

<video src="docs/media/detection-demo.mp4" poster="docs/media/detection-demo-poster.png" width="100%" controls muted loop playsinline>
  <a href="https://ocrspeed.demo.moodscope.in/api/media/videos/af1348c2-9884-4499-a1e1-6447e84f6ee5.mp4">
    <img src="docs/media/detection-demo-poster.png" alt="Click to watch live Speed OCR detection video" width="100%" />
  </a>
</video>

<sub>
  <strong>▶ Click the video or <a href="https://ocrspeed.demo.moodscope.in/api/media/videos/af1348c2-9884-4499-a1e1-6447e84f6ee5.mp4">watch the live MP4 stream</a></strong> · Bundled clip: <a href="docs/media/detection-demo.mp4"><code>docs/media/detection-demo.mp4</code></a> (4.2s)
</sub>

</div>

### Real ANPR Capture Breakdown

Every triggered vehicle crossing stores the full vehicle frame, the cropped license plate, the OCR reading, the measured speed, and the short annotated video clip.

| Full Vehicle Snapshot | Cropped License Plate | Extracted Telemetry |
| :---: | :---: | :--- |
| <img src="docs/media/sample-vehicle.jpg" alt="Captured Vehicle MH40CX6277" width="380" /> | <img src="docs/media/sample-plate.jpg" alt="Cropped License Plate MH40CX6277" width="240" /> | **Plate:** `MH40CX6277`<br>**Speed:** `16.4 km/h` (`16.37 km/h`)<br>**Vehicle Type:** `car`<br>**Camera:** `Main Gate`<br>**Source:** [Live Demo Capture](https://ocrspeed.demo.moodscope.in/vehicles/c1fd7570-d2ca-4678-8347-fb281ef397a5) |

---

## 📸 Platform Walkthrough

### Capture Record Detail
Inspect every capture with side-by-side full screenshot, license plate crop, and detection clip—plus inline editing for OCR corrections, speed adjustments, and deletion.

<img src="docs/media/capture-detail.png" alt="Capture Record Detail View" width="100%" />

<br />

### Traffic Analytics & Speed Distribution
Real-time KPIs, vehicle-type breakdown, speed-band distribution, 14-day daily capture trend, and per-camera volume comparisons with date, time, camera, and speed filtering.

<img src="docs/media/analysis.png" alt="Traffic Analytics Page" width="100%" />

<br />

### Multi-Camera RTSP Management
Configure, enable, or disable surveillance camera endpoints directly from the console. Changes are picked up automatically by the orchestrator worker pool.

<img src="docs/media/cameras.png" alt="Camera Manager Page" width="100%" />

---

## ✨ Key Features

| Capability | Description |
| :--- | :--- |
| **Multi-Camera Orchestration** | `orchestrator.py` spawns one isolated worker process per active camera from PostgreSQL, monitors heartbeats via Redis, restarts on config changes or stale streams, and enforces crash-loop cooldown protection. |
| **Speed Estimation & ROI Gates** | Supports homography / bird's-eye calibration and configurable polygon ROI + dual speed-gate lines (`gate_distance_meters`) per camera, with an optional C++ speed engine. |
| **Vehicle Detection & ANPR OCR** | YOLOv8 vehicle & license-plate detection (`yolov8s.pt`, `license_plate.pt`) paired with Keras OCR (`best.keras`) and plate validation rules. |
| **Live WebSocket Streaming** | Redis-backed live frame relays for single-camera and multi-camera matrix views, plus a live capture feed (`/vehicles/ws/live`) pushing new rows as they arrive. |
| **Enforcement Dashboard & Export** | Search/filter 25,000+ captures by camera, vehicle type, partial plate, date/time range, and overspeed status, with one-click **Export XLSX**. |
| **Role-Based Access Control** | JWT-authenticated API supporting `admin`, `operator`, and `viewer` roles across dashboards, live feeds, camera management, zones, and user administration. |

---

## Architecture

```mermaid
flowchart LR
    subgraph Sources["Camera Sources"]
        CAM1["RTSP Camera 1<br/>(Main Gate)"]
        CAM2["RTSP Camera N<br/>(Back Gate)"]
    end

    subgraph Pipeline["highway-detection/"]
        ORCH["orchestrator.py<br/>Process Pool & Health Monitor"]
        CV["YOLOv8 + Tracker<br/>Speed Gates / Homography<br/>ANPR Plate OCR"]
    end

    subgraph Data["State & Storage"]
        REDIS[("Redis<br/>Frames, FPS & Heartbeats")]
        PG[("PostgreSQL<br/>vehicle_data, camera,<br/>zones, users")]
        MEDIA[("Media Store<br/>Screenshots, Plates, MP4")]
    end

    subgraph Backend["backend/ (FastAPI)"]
        API["REST API + JWT Auth<br/>XLSX Export"]
        WS["WebSocket Relays<br/>/cameras/ws/stream<br/>/vehicles/ws/live"]
    end

    subgraph Frontend["frontend/ (React 19 + Vite)"]
        UI["Enforcement Console<br/>Dashboard · Live · Analysis<br/>Cameras · Zones · Admin"]
    end

    CAM1 & CAM2 --> ORCH --> CV
    CV -->|"JPEG frames & heartbeats"| REDIS
    CV -->|"POST /vehicles or SQL"| PG
    CV --> MEDIA
    REDIS --> WS
    PG --> API & WS
    MEDIA --> API
    API & WS <--> UI
```

---

## Project Structure

```text
speed_ocr/
├── backend/                     # FastAPI server (REST + WebSockets + static /media)
│   ├── app/
│   │   ├── routers/             # auth, users, vehicles, zones, cameras
│   │   ├── config.py            # Environment settings
│   │   ├── database.py          # SQLAlchemy session & engine
│   │   ├── deps.py              # Auth / role dependencies
│   │   ├── main.py              # App entry point & camera WebSocket relays
│   │   ├── models.py            # ORM models (vehicle_data, camera, zones, users)
│   │   ├── schemas.py           # Pydantic schemas
│   │   └── security.py          # Password hashing & JWT helpers
│   ├── .env.example
│   ├── requirements.txt
│   └── seed_admin.py            # Create initial admin account
├── frontend/                    # React 19 + Vite + Ant Design + Tailwind CSS + Recharts
│   └── src/
│       ├── pages/               # Dashboard, Live, Analysis, Cameras, Zones, VehicleDetail, Admin, Login
│       ├── components/          # Shared layout, sidebar, modals, protected routes
│       ├── context/             # Auth & Theme providers
│       ├── api/                 # Axios API client
│       └── hooks/
├── highway-detection/           # Multi-camera CV & ANPR pipeline
│   ├── anpr/                    # Plate detector, Keras OCR, validation
│   ├── calibration/             # Homography & bird's-eye calibration tools
│   ├── cpp/                     # C++ speed engine
│   ├── detection/               # Vehicle detector & tracker
│   ├── integration/             # run_pipeline.py
│   ├── speed/                   # Speed calculator, coordinate mapper, smoother
│   ├── orchestrator.py          # DB-synced camera worker supervisor
│   └── config.py                # Device & model configuration
├── docs/media/                  # README screenshots, sample captures & detection video
├── speed_ocr.sql                # PostgreSQL schema dump
└── start.sh                     # Convenience launcher for backend + orchestrator
```

---

## Quick Start

### Prerequisites
- **Python 3.10+**
- **Node.js 18+** & npm
- **PostgreSQL** (initialized with `speed_ocr.sql`)
- **Redis** (required for live camera frames & worker heartbeats)

### 1. Backend (FastAPI)

```bash
cd backend
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt

cp .env.example .env
# Edit .env with your DATABASE_URL, SECRET_KEY, REDIS_HOST/PORT, and CORS_ORIGINS

# Seed the first admin user
python seed_admin.py admin YourStrongPassword123

uvicorn app.main:app --reload --port 8000
```

Interactive OpenAPI docs: `http://localhost:8000/docs`

### 2. Frontend (React + Vite)

```bash
cd frontend
npm install
cp .env.example .env   # Set VITE_API_BASE if the backend is not on localhost:8000
npm run dev
```

Open `http://localhost:5173` and sign in with the admin user you created.

### 3. Detection Orchestrator (Optional — Live RTSP Cameras)

```bash
cd highway-detection
pip install -r requirements.txt
# Ensure DATABASE_URL and Redis settings are configured in .env
python orchestrator.py
```

On Linux servers, [`start.sh`](start.sh) starts both `uvicorn` (port `8001`) and `orchestrator.py` together.

---

## Environment Configuration

Key variables from [`backend/.env.example`](backend/.env.example):

| Variable | Example | Description |
| :--- | :--- | :--- |
| `DATABASE_URL` | `postgresql+psycopg2://postgres:password@localhost:5432/ocr` | PostgreSQL connection string |
| `SECRET_KEY` | `change-this-to-a-long-random-string` | JWT signing key |
| `ALGORITHM` | `HS256` | JWT signing algorithm |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `480` | Token expiration window |
| `SPEED_LIMIT_KMH` | `60` | Threshold used to flag overspeed violations |
| `MEDIA_ROOT` | `./media` | Storage root for screenshots, plates, and videos (served at `/media`) |
| `CORS_ORIGINS` | `http://localhost:5173,...` | Comma-separated allowed frontend origins |
| `REDIS_HOST` / `REDIS_PORT` | `localhost` / `6379` | Redis instance for live frame streaming & heartbeats |
| `SKIP_AUTH` | `0` | Set to `1` only for local testing without auth |

---

## API Reference

| Group | Method & Path | Description |
| :--- | :--- | :--- |
| **Health** | `GET /`, `GET /health` | Service status and health check |
| **Auth** | `POST /auth/login`, `GET /auth/me`, `POST /auth/logout` | JWT login, current user profile, logout |
| **Vehicles** | `GET /vehicles`, `GET /vehicles/{id}`, `POST /vehicles`, `PATCH /vehicles/{id}`, `DELETE /vehicles/{id}` | Paginated filtered captures, detail view, multipart ingest, edit, delete |
| **Analytics** | `GET /vehicles/stats`, `GET /vehicles/analysis`, `GET /vehicles/types`, `GET /vehicles/camera-counts`, `GET /vehicles/export` | Totals, overspeed counts, charts, vehicle/camera breakdowns, XLSX export |
| **Cameras** | `GET /cameras`, `GET /cameras/{id}`, `POST /cameras`, `PUT /cameras/{id}`, `DELETE /cameras/{id}`, `GET /cameras/{id}/snapshot` | Camera CRUD and single-frame JPEG snapshot |
| **Zones** | `GET /zones`, `GET /zones/{id}`, `POST /zones`, `PUT /zones/{id}`, `DELETE /zones/{id}` | Manage ROI polygons and dual speed gates |
| **Users** | `GET /users`, `POST /users`, `PATCH /users/{id}`, `DELETE /users/{id}` | Admin-only user management |
| **WebSockets** | `WS /vehicles/ws/live?token=<jwt>`<br>`WS /cameras/{id}/ws?token=<jwt>`<br>`WS /cameras/ws/stream?token=<jwt>` | Real-time capture feed, single-camera frame stream, multi-camera matrix stream |

### Ingesting From a Custom OCR Pipeline

Point your camera or inference script at `POST /vehicles` using `multipart/form-data`:

- Fields: `vehicle_type`, `license_plate_text`, `license_plate_raw_ocr`, `speed`
- Files: `screenshot`, `license_plate_image` (and optional video)

Uploaded assets are stored under `backend/media/` and served at `/media/...`. The dashboard live feed picks up new captures automatically.

---

## Roles

- **`admin`** — Full access, including user administration (`/admin`)
- **`operator`** — Dashboard, live feed, analysis, cameras, zones, and edit/delete captures
- **`viewer`** — Read-only access to dashboard and live feed

---

## Branch Notes

- **`gate_dev4.1` (and earlier):** Single RTSP URL mode, without Redis.
- **`gate_dev5` (and later):** Multi-camera RTSP support powered by Redis.

---

<div align="center">
  <sub>Built by <a href="https://github.com/MoodScopeAI">MoodScope AI</a> · Live demo at <a href="https://ocrspeed.demo.moodscope.in/">ocrspeed.demo.moodscope.in</a></sub>
</div>
