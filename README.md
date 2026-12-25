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
