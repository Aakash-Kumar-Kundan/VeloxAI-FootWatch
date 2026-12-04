<p align="center">
  <img src="docs/readme/hero-banner.svg" alt="VeloxAI · FootWatch — Edge-to-Cloud Footpath Encroachment Detection & Automated E-Challan Platform" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/ROS%202-Humble-22314E?style=for-the-badge&logo=ros&logoColor=white" alt="ROS 2 Humble" />
  <img src="https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.11" />
  <img src="https://img.shields.io/badge/YOLOv8-Ultralytics-00FFFF?style=for-the-badge&logo=yolo&logoColor=black" alt="YOLOv8" />
  <img src="https://img.shields.io/badge/FastAPI-0.116-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/React-19%20%2B%20TypeScript-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React 19" />
  <img src="https://img.shields.io/badge/AWS-Serverless%20%2B%20IoT-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" alt="AWS Serverless" />
  <img src="https://img.shields.io/badge/Terraform-IaC-7B42BC?style=for-the-badge&logo=terraform&logoColor=white" alt="Terraform" />
</p>

<p align="center">
  <strong>Real-time footpath encroachment detection at the edge, durable cloud telemetry, Gemini-enriched e-challan generation, and a live operations console.</strong>
</p>

<p align="center">
  <a href="#-architecture">Architecture</a> •
  <a href="#-e-challan-pipeline">E-Challan Flow</a> •
  <a href="#-repository-map">Repository Map</a> •
  <a href="#-api-surface">API Surface</a> •
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-cloud-infrastructure">AWS & Terraform</a>
</p>

---

## 🎯 Overview

<table>
  <tr>
    <td width="64%" valign="top">
      <p><strong>VeloxAI · FootWatch</strong> is an end-to-end civic enforcement platform engineered for <strong>low-cost edge compute</strong> (Raspberry Pi 400 / local webcam runtimes) and a <strong>free-tier-first AWS serverless backend</strong>.</p>
      <ul>
        <li><strong>Edge-First Vision:</strong> Runs YOLOv8 two-wheeler detection, multi-frame tracking, Kalman speed estimation, and PaddleOCR plate recognition locally—never streaming raw video to the cloud.</li>
        <li><strong>Confirmed-Only Persistence:</strong> Ephemeral camera telemetry expires via DynamoDB TTL; only verified footpath encroachment events and evidence crops are persisted.</li>
        <li><strong>Offline Resilience:</strong> Edge nodes buffer events in a local SQLite spool (<code>mqtt_spool.db</code>) with exponential-backoff replay across AWS IoT Core (MQTT/TLS) and HTTP mirror endpoints.</li>
        <li><strong>Automated E-Challan Engine:</strong> Once confirmed, backend workers gate on OCR confidence, enrich legal context with Gemini (with deterministic fallback), and render downloadable PDF challans.</li>
        <li><strong>Live Operator Console:</strong> React 19 + TypeScript + TanStack Query + Recharts dashboard for camera health, violation triage, evidence inspection, and PDF challan download.</li>
      </ul>
    </td>
    <td width="36%" align="center" valign="middle">
      <img src="docs/readme/project-art.webp" alt="VeloxAI FootWatch Edge-to-Map Illustration" width="270" />
      <br />
      <sub><em>Edge observation → cloud verification → operator review</em></sub>
    </td>
  </tr>
</table>

---

## 🏗 Architecture

```mermaid
flowchart LR
    subgraph EDGE["📷 Edge Layer (Raspberry Pi 400 / Local Python)"]
        CAM["camera_node<br/>(fw_sensor_bridge)"] --> INF["inference_node<br/>(YOLOv8 Two-Wheeler)"]
        INF --> TRK["tracking + speed<br/>(Kalman Estimator)"]
        TRK --> VIO["violation_aggregator<br/>(ROI + PaddleOCR)"]
        VIO --> BRG["cloud_bridge<br/>(MQTT TLS + HTTP + SQLite Spool)"]
    end

    subgraph CLOUD["☁️ AWS Serverless Backbone (Terraform IaC)"]
        IOT["AWS IoT Core"] --> APIGW["API Gateway HTTP API"]
        BRG -->|"Telemetry & Violations"| IOT
        BRG -->|"HTTP Mirror"| APIGW
        BRG -->|"Presigned PUT"| S3[("Amazon S3<br/>Evidence & Challan PDFs")]
        APIGW --> ING["Ingest Lambda<br/>(FastAPI + Mangum)"]
        ING -->|"Ephemeral TTL"| DDB_LIVE[("DynamoDB<br/>CameraLiveState")]
        ING -->|"Confirmed Event"| SQS["Amazon SQS + DLQ"]
        SQS --> WRK["Violation Worker<br/>(Gemini + PDF Challan)"]
        WRK --> DDB_VIO[("DynamoDB<br/>Violations + GSIs")]
        WRK --> S3
        APIGW --> QRY["Query Lambda<br/>(FastAPI + Mangum)"]
        QRY --> DDB_LIVE
        QRY --> DDB_VIO
        QRY --> S3
    end

    subgraph UI["🖥️ Operator Console (S3 + CloudFront)"]
        DASH["React 19 + Vite<br/>TanStack Query + Recharts"]
        QRY -->|"Polling & Signed URLs"| DASH
    end

    style EDGE fill:#0f201b,stroke:#34d399,color:#ecfdf5
    style CLOUD fill:#111827,stroke:#f59e0b,color:#f9fafb
    style UI fill:#172554,stroke:#60a5fa,color:#eff6ff
```

---

## 🧾 E-Challan Pipeline

Confirmed violations follow a deterministic edge-to-legal pipeline documented in [`footwatch/docs/challan-feature-architecture.md`](footwatch/docs/challan-feature-architecture.md):

```mermaid
sequenceDiagram
    autonumber
    participant Edge as Edge Vision (ROS 2 / Python)
    participant S3 as Amazon S3 (Evidence Bucket)
    participant Ingest as Ingest API (/v1/violations)
    participant Worker as SQS Violation Worker
    participant Gemini as Gemini Enrichment + PDF Engine
    participant UI as Operator Dashboard

    Edge->>Edge: Confirm ROI encroachment + stable track + OCR
    Edge->>S3: Upload vehicle_highlighted, full_frame, plate_crop_raw/enhanced
    Edge->>Ingest: POST /v1/violations + /evidence-complete
    Ingest->>Worker: Enqueue violation job (SQS)
    Worker->>Worker: Gate on OCR confidence & evidence readiness
    Worker->>Gemini: Generate structured legal summary (or deterministic fallback)
    Worker->>S3: Render & store <violation_id>-challan.pdf
    UI->>Ingest: GET /v1/violations/{id} & /challan-download
    Ingest-->>UI: Legal summary + downloadable PDF challan
```

---

## 📦 Repository Map

| Module | Purpose | Key Technologies | Documentation |
| :--- | :--- | :--- | :--- |
| [`edge_ros2/`](edge_ros2) | Production ROS 2 Humble workspace for Raspberry Pi 400 (`fw_*` nodes, MQTT/HTTP bridge, SQLite spool) | ROS 2 Humble, YOLOv8, Kalman Filter, AWS IoT TLS | [`edge_ros2/README.md`](edge_ros2/README.md) |
| [`objective_3_footpath/`](objective_3_footpath) | Standalone Python 3.11 edge vision runtime, ROI/speed calibration & Streamlit webcam lab | Ultralytics YOLOv8, OpenCV, PaddleOCR, Streamlit | [`README_SETUP.md`](objective_3_footpath/README_SETUP.md) |
| [`Backend/`](Backend) | Modular FastAPI Ingest & Query APIs, SQS workers, local dev runner & AWS Terraform IaC | Python 3.11, FastAPI, Mangum, Boto3, Terraform | [`Backend/README.md`](Backend/README.md) |
| [`Frontend/`](Frontend) | Operator monitoring & triage web console (live cameras, analytics, violation details, evidence) | React 19, TypeScript, Vite, TanStack Query, Recharts | [`Frontend/README.md`](Frontend/README.md) |
| [`footwatch/`](footwatch) | Integrated Challan Generation release (Gemini enrichment, PDF challan renderer, Challan UI panel) | FastAPI, React, Challan Engine, Architecture Spec | [`challan-feature-architecture.md`](footwatch/docs/challan-feature-architecture.md) |
| [`docs/`](docs) | Design plans, architecture artwork, and project visual assets | Markdown, SVG, WebP | [`tech-stack.md`](tech-stack.md) |

<details>
<summary><strong>📂 View ROS 2 Edge Packages & Frontend Pages</strong></summary>

* **ROS 2 Packages (`edge_ros2/ros2_ws/src/`):** `fw_msgs`, `fw_sensor_bridge`, `fw_inference_node`, `fw_tracking_speed_node`, `fw_plate_ocr_node`, `fw_violation_aggregator`, `fw_health_node`, `fw_ros2_mqtt_bridge`, `fw_launch`
* **Frontend Pages (`footwatch/Frontend/src/pages/`):** `DashboardPage`, `LivePage`, `ViolationsPage`, `ViolationDetailsPage` (with `ChallanPanel` & `EvidenceViewer`), `CameraLabPage`, `SystemHealthPage`

</details>

---

## 🔌 API Surface

Defined in [`Backend/services/contracts/openapi.yaml`](Backend/services/contracts/openapi.yaml) and extended in [`footwatch/Backend/services/query_api/app.py`](footwatch/Backend/services/query_api/app.py):

| Method | Endpoint | Layer | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/v1/telemetry` | Ingest API | Accept ephemeral live camera telemetry (fps, latency, status) |
| `POST` | `/v1/violations` | Ingest API | Queue confirmed footpath encroachment metadata |
| `POST` | `/v1/violations/{id}/evidence-complete` | Ingest API | Signal completion of S3 evidence asset uploads |
| `GET` | `/v1/live/cameras` | Query API | List active camera health & live state |
| `GET` | `/v1/violations` | Query API | Filter violations by `camera_id`, `plate`, `class`, `status`, `from`, `to` |
| `GET` | `/v1/violations/summary` | Query API | Aggregate dashboard KPIs and distributions |
| `GET` | `/v1/violations/{id}` | Query API | Fetch full violation metadata & challan status |
| `GET` | `/v1/violations/{id}/evidence-url` | Query API | Retrieve signed evidence URL (`full_frame`, `plate_crop_raw`, etc.) |
| `GET` | `/v1/violations/{id}/challan-download` | Query API | Download generated PDF e-challan (`application/pdf`) |
| `GET` | `/v1/alerts` | Query API | Fetch recent operational system alerts |
| `GET` / `PUT` | `/v1/edge/config` & `/v1/edge/live-preview` | Query API | Inspect or update edge configuration & live preview frame |

---

## 🚀 Quick Start

<details open>
<summary><strong>1️⃣ Backend Services (Ingest API · Query API · Violation Worker)</strong></summary>

```powershell
cd Backend
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt

# Terminal 1 — Ingest API (port 8000)
.\.venv\Scripts\python.exe -m uvicorn services.ingest_api.app:app --reload --port 8000

# Terminal 2 — Query API (port 8001)
.\.venv\Scripts\python.exe -m uvicorn services.query_api.app:app --reload --port 8001

# Terminal 3 — Queue Worker
.\.venv\Scripts\python.exe -m services.workers.process_violation_queue.handler
```

</details>

<details>
<summary><strong>2️⃣ Frontend Operator Console (React 19 + Vite)</strong></summary>

```powershell
cd footwatch\Frontend   # or .\Frontend
npm install
npm run dev
```

Set the frontend API base URL to `http://localhost:8001` in `.env` when testing against the local Query API. Run unit and E2E tests via `npm run test:run` and `npm run test:e2e`.

</details>

<details>
<summary><strong>3️⃣ Standalone Edge Vision & Streamlit Lab (Windows / Python 3.11)</strong></summary>

```powershell
cd objective_3_footpath
PowerShell -ExecutionPolicy Bypass -File .\scripts\run_setup_and_test.ps1

# Launch interactive Streamlit webcam & OCR lab (http://localhost:8501)
PowerShell -ExecutionPolicy Bypass -File .\scripts\run_streamlit.ps1

# Sync confirmed local violations to Backend Ingest API
PowerShell -ExecutionPolicy Bypass -File .\scripts\run_backend_sync.ps1
```

</details>

<details>
<summary><strong>4️⃣ ROS 2 Humble Edge Runtime (Raspberry Pi 400 / Ubuntu 22.04)</strong></summary>

```bash
cd edge_ros2
bash scripts/setup.sh

# Place weights in edge_ros2/models/ and AWS IoT certs in edge_ros2/certs/
export FW_INGEST_API_KEY="<your-ingest-api-key>"
bash scripts/start.sh all

# Or test the cloud bridge locally without camera hardware:
python test_mqtt_local.py --mode mock
python -m pytest tests -q
```

</details>

---

## ☁️ Cloud Infrastructure

The AWS serverless footprint in [`Backend/infra/terraform/`](Backend/infra/terraform) is designed around AWS Free Tier guardrails (see [`tech-stack.md`](tech-stack.md) and [`Backend/docs/runbooks/deploy.md`](Backend/docs/runbooks/deploy.md)):

| Layer | AWS Service | Role |
| :--- | :--- | :--- |
| **API & Compute** | API Gateway HTTP API · AWS Lambda | Serverless ingestion & query endpoints via Mangum + FastAPI |
| **Async & Alerts** | Amazon SQS (+ DLQ) · Amazon SNS | Decoupled challan/violation processing & dead-letter isolation |
| **Data & Media** | Amazon DynamoDB · Amazon S3 | `CameraLiveState` (TTL), `Violations` (+ GSIs), evidence & PDF storage |
| **Edge & Delivery** | AWS IoT Core · Amazon CloudFront | TLS MQTT ingestion from Pi 400 & global static console CDN |
| **Governance** | AWS IAM · STS · CloudWatch | Least-privilege roles, temporary credentials & bounded log retention |

Validate Terraform locally without AWS credentials:

```powershell
terraform -chdir=Backend/infra/terraform init -input=false -backend=false
terraform -chdir=Backend/infra/terraform validate
terraform -chdir=Backend/infra/terraform plan -input=false -refresh=false -var="local_mode=true"
```

---

## 📚 Guides & Runbooks

* [IoT & ML Development Guide](IoT_ML_Development_Guide.md)
* [Footpath Enforcement ML Guide](Objective_3_Footpath_Enforcement_ML_Guide.md)
* [Objective 3 Production-Grade Guide](Objective3_ProductionGrade_Guide.md)
* [Challan Feature Architecture](footwatch/docs/challan-feature-architecture.md)
* [AWS Free-Tier Tech Stack](tech-stack.md)
* [Backend Deployment Runbook](Backend/docs/runbooks/deploy.md)

---

<p align="center">
  Maintained by <a href="https://github.com/Aakash-Kumar-Kundan"><strong>Aakash Kumar Kundan</strong></a> · Originally built on the FootWatch stack
</p>
