<div align="center">

# SPEED·OCR

### AI-Powered Vehicle Speed Estimation, ANPR & Traffic Enforcement Platform

![Computer Vision](https://img.shields.io/badge/Computer%20Vision-YOLOv8%20%2B%20OCR-111F68?style=for-the-badge)
![Real-Time](https://img.shields.io/badge/Streaming-Multi--Camera%20Live-0D9488?style=for-the-badge)

<br />

<img src="docs/media/dashboard.png" alt="Speed OCR Enforcement Console Dashboard" width="100%" />

</div>

---

## Overview

**Speed OCR** transforms standard surveillance cameras into automated traffic monitoring and enforcement stations. It detects and tracks vehicles in real time, measures their speed across calibrated lanes, reads license plates using OCR, and streams every event into a centralized web console.

Designed for highways, gated campuses, industrial sites, and smart-city corridors.

---

## Live Detection in Action

Real annotated output from the pipeline showing the configured monitoring zone, dual speed-gate lines, and active vehicle tracking:

<div align="center">

<img src="docs/media/detection-demo.gif" alt="Live Speed OCR detection video showing vehicle tracking, ROI zone, and speed gates" width="100%" />

<sub><strong>Auto-playing preview</strong> · <a href="docs/media/detection-demo.mp4">Full MP4 clip</a></sub>

</div>

### Automated Capture Example

Each vehicle crossing automatically logs a full snapshot, a cropped license plate image, the recognized plate number, measured speed, and a video clip.

| Vehicle Snapshot | Plate Crop | Captured Telemetry |
| :---: | :---: | :--- |
| <img src="docs/media/sample-vehicle.jpg" alt="Captured Vehicle MH40CX6277" width="360" /> | <img src="docs/media/sample-plate.jpg" alt="Cropped License Plate MH40CX6277" width="220" /> | **Plate:** `MH40CX6277`<br>**Speed:** `16.4 km/h`<br>**Type:** `Car`<br>**Gate:** `Main Gate` |

---

## Key Capabilities

- **Automated Speed Estimation** — Measures vehicle speed accurately using calibrated dual-gate zones and perspective mapping.
- **License Plate Recognition (ANPR)** — Detects, crops, reads, and validates license plates from moving traffic.
- **Multi-Camera Monitoring** — Supervises multiple live camera feeds simultaneously with automatic health monitoring and recovery.
- **Real-Time Alerts & Dashboard** — Flags overspeeding events instantly with searchable capture history, partial-plate lookup, and spreadsheet export.
- **Traffic Analytics** — Tracks vehicle counts, speed distributions, daily volume trends, and per-camera activity.
- **Role-Based Console** — Supports secure operator, viewer, and administrator access levels.

---

## Platform Preview

| Capture Review | Traffic Analytics |
| :---: | :---: |
| <img src="docs/media/capture-detail.png" alt="Capture Detail View" width="100%" /> | <img src="docs/media/analysis.png" alt="Traffic Analytics Dashboard" width="100%" /> |
| Full vehicle frame, plate crop, video clip, and inline record editing. | KPI summaries, vehicle breakdown, speed bands, and daily trends. |

### Camera Management

<img src="docs/media/cameras.png" alt="Camera Management View" width="100%" />

---

## Tech Stack

`YOLOv8` · `OpenCV` · `Keras OCR` · `Python` · `FastAPI` · `Redis` · `PostgreSQL` · `React` · `WebSockets`

---

## Setup & Running Locally

### Prerequisites

- **Python 3.10+**
- **Node.js 18+** & npm
- **PostgreSQL** (import `speed_ocr.sql` to initialize tables)
- **Redis** (required for live camera frame streaming and worker heartbeats)

### 1. Backend (FastAPI)

```bash
cd backend
python3 -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env
# Update DATABASE_URL, SECRET_KEY, REDIS_HOST/PORT, and CORS_ORIGINS in .env

# Create the initial admin user
python seed_admin.py admin YourStrongPassword123

# Start the API server (port 8001 matches frontend/.env.example)
uvicorn app.main:app --reload --port 8001
```

API docs will be available at `http://localhost:8001/docs`.

### 2. Frontend (React + Vite)

```bash
cd frontend
npm install

cp .env.example .env
# Ensure VITE_API_BASE points to your backend (default: http://localhost:8001)

npm run dev
```

Open the local URL printed by Vite and sign in with the admin credentials you created.

### 3. Detection Pipeline (Optional — Live RTSP Cameras)

Place your trained weights inside `highway-detection/models/`:

- `yolov8s.pt` (vehicle detector, configurable via `YOLO_MODEL_SIZE`)
- `license_plate.pt` (license plate detector)
- `best.keras` (OCR model)
- `plate_config.yaml` (already included)

Then install dependencies and start the orchestrator:

```bash
cd highway-detection
pip install -r requirements.txt
python orchestrator.py
```

---

## Dataset Preparation & Model Training

This repository includes inference and deployment code; training scripts are run separately using your own labeled traffic/plate datasets and exported into `highway-detection/models/`.

### 1. Dataset Preparation

**A. License Plate Detector (YOLOv8)**

1. Collect diverse images covering day/night, motion blur, rain, and camera angles matching your target lanes.
2. Annotate bounding boxes for a single class (`license_plate`) in **YOLO format** (`class cx cy w h`, normalized `0–1`).
3. Split the dataset (e.g., **80% train / 15% val / 5% test**) and avoid leaking consecutive frames from the same video across splits:

   ```text
   plates_dataset/
   ├── images/
   │   ├── train/
   │   └── val/
   ├── labels/
   │   ├── train/
   │   └── val/
   └── data.yaml
   ```

   Example `data.yaml`:

   ```yaml
   path: ./plates_dataset
   train: images/train
   val: images/val
   names:
     0: license_plate
   ```

**B. Plate OCR Model (Keras)**

1. Crop tight license plate images (ideally from your trained detector) and pair each image with its ground-truth plate text in a CSV (`image_path,label`).
2. Clean and normalize labels to match `highway-detection/models/plate_config.yaml`:
   - **Alphabet:** `0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ_` (uppercase only, `_` for padding)
   - **Max length:** `10` characters (`max_plate_slots: 10`)
   - **Input image spec:** `128×64` (`img_width: 128`, `img_height: 64`), RGB, aspect-ratio preserved with `area` interpolation
3. Filter out unreadable/corrupted crops and split into train/validation sets.

### 2. Model Training

**A. Train the License Plate Detector**

```bash
pip install ultralytics

yolo detect train \
  model=yolov8s.pt \
  data=plates_dataset/data.yaml \
  epochs=100 \
  imgsz=640 \
  batch=16 \
  device=0
```

After training completes, copy the best checkpoint to the pipeline models folder:

```bash
cp runs/detect/train/weights/best.pt highway-detection/models/license_plate.pt
```

**B. Train the Plate OCR Model**

1. Train a slot-based CNN/CRNN classifier using **Keras (`>=3.15`)** with the exact preprocessing and label encoding defined in `highway-detection/models/plate_config.yaml`:
   - Resize images to `128×64` RGB keeping aspect ratio (`cv2.INTER_AREA`), padded to match the target size.
   - Right-pad every plate string with `_` to `10` characters and encode each slot against the 37-character alphabet (`0-9`, `A-Z`, `_`).
   - Apply light augmentations (brightness/contrast jitter, small perspective/rotation shifts, mild Gaussian blur) to match real CCTV conditions.
   - Monitor **exact full-plate accuracy** (all 10 slots correct) on the validation set to select the best checkpoint.
2. Save the final model as `best.keras` and place it alongside `plate_config.yaml`:

   ```text
   highway-detection/models/
   ├── yolov8s.pt
   ├── license_plate.pt
   ├── best.keras
   └── plate_config.yaml
   ```

> **Tip:** Evaluate end-to-end on real recorded clips before deploying—check vehicle detection recall, plate crop tightness, exact-match OCR accuracy, and calibrated speed accuracy against a known ground truth.
