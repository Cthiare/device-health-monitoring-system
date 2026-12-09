# AI-Powered Device Health Monitoring System

An end-to-end system that detects drops, throws and crushing impacts on rugged handheld Android computers, scores each event with a small on-device neural network, and escalates it to a cloud pipeline where an LLM classifies the incident and rates its severity against the device model's rated specifications.

Built as a four-person **university senior design project** (UNC Charlotte, Computer Engineering, Spring to Fall 2026) with an industry sponsor.

> **About this repository.** This is a write-up of how the system was designed and built. It deliberately contains **no source code, trained models, datasets, credentials, endpoints, or sponsor documents**. Those live in a private repository. Everything here is written from the author's own understanding of the design, at the level of architecture, algorithms and engineering decisions. Views are the author's own.

---

## The problem

Rugged devices used on warehouse floors, loading docks and in vehicles get dropped, thrown and crushed. Most of that damage goes unreported until a device fails, and nobody can say whether a given drop was within the device's rating or an outlier that deserves inspection.

The goal was to turn every device into its own incident recorder:

1. **Notice** a physical impact the moment it happens, even with no network.
2. **Characterise** it: was it a fall or a throw, how far, how hard, what was the device doing beforehand?
3. **Judge** it against what that specific device model is rated to survive.
4. **Tell** the right person, with a plain-language summary.

## System at a glance

```mermaid
flowchart LR
  subgraph Device["Rugged Android device (Kotlin)"]
    S["Accelerometer, gyroscope,<br/>context sensors"] --> R["Resample to a<br/>uniform time grid"]
    R --> T["Impact trigger +<br/>fixed-length window"]
    T --> G["On-device GRU anomaly<br/>scorer (ONNX Runtime)"]
    T --> F["Physics features: free-fall,<br/>drop height, impact pulses,<br/>motion context"]
    G --> B["Incident batcher"]
    F --> B
    B --> Q[("Offline-safe<br/>queue")]
    B --> UI["Alert overlay +<br/>History tab"]
  end

  Q -- "gRPC batch over TLS" --> C

  subgraph Cloud["Google Cloud"]
    C["Cloud Run<br/>gRPC ingest"] --> LG["LangGraph<br/>workflow"]
    LG <--> RAG["Vertex AI RAG Engine<br/>(device spec corpus)"]
    LG --> LLM["Gemini"]
    C --> DB[("PostgreSQL")]
    LG --> DB
    API["FastAPI REST"] --> DB
    LG --> FCM["Firebase Cloud<br/>Messaging"]
  end

  FCM --> Device
  Web["Fleet dashboard (web)"] --> API
```

## Highlights

- **Always-on, battery-conscious sensing.** A foreground service samples the IMU at the fastest rate the hardware offers, restarts after reboot, and keeps working with the screen off.
- **Tiny model, big job.** A single-layer GRU forecaster scores each impact window on the device in well under a millisecond. It is trained only on normal motion, so anything it fails to predict is flagged. No labelled "damage" dataset is required.
- **Physics, not just ML.** Free-fall duration gives drop height and impact velocity; impact pulses give delta-v; motion context says whether the device was holstered, in a hand or in a vehicle.
- **Offline-first delivery.** Results are persisted locally and uploaded in per-incident batches with per-item acknowledgements, so nothing is lost in dead zones.
- **Grounded LLM analysis.** Retrieval-augmented generation over device specification documents lets the LLM compare each event with the device's rated drop, tumble and sealing limits instead of guessing.
- **Testable by construction.** Every stage of the on-device pipeline is deterministic and unit-tested, and the Kotlin implementation is checked against the Python training reference for numerical parity.

## Tech stack

| Layer | Technologies |
|---|---|
| Mobile app | Kotlin, Jetpack Compose, Coroutines/Flow, Room, Android foreground services, FCM |
| On-device ML | GRU (trained in Python), exported to ONNX, run with ONNX Runtime |
| Transport | Protocol Buffers over gRPC, with a REST API for auth and dashboard reads |
| Cloud | Google Cloud Run, Vertex AI RAG Engine, Gemini, LangGraph, Firebase Cloud Messaging, Cloud Storage |
| Data | PostgreSQL on GCP, FastAPI |
| Dashboard | React web app, also embedded in the Android app |
| Dev and test | JUnit, Docker Compose (local Postgres plus API), Gradle |

## Documentation

| Doc | What it covers |
|---|---|
| [Architecture](docs/architecture.md) | Components, data flow, incident lifecycle, key design decisions |
| [On-device detection](docs/on-device-detection.md) | Sensor pipeline, trigger and windowing, GRU scoring, physics features |
| [Android app](docs/android-app.md) | Background service, offline queue, sessions and roles, UI, notifications |
| [Cloud backend](docs/cloud-backend.md) | gRPC ingest, LangGraph and RAG analysis, data model, auth |
| [Testing and validation](docs/testing-and-validation.md) | Parity testing, unit tests, threshold calibration, local dev environment |
| [Lessons learned](docs/lessons-learned.md) | What worked, what bit us, what we would do differently |

## My contributions

<!-- Edit this section to match exactly what you want to claim. Drafted from the resume. -->

- Designed and built the **cloud AI backend** on Cloud Run: gRPC ingest, LangGraph workflows orchestrating Gemini for per-incident analysis and scheduled fleet-health monitoring, and FCM alerting.
- Built the **RAG layer** on Vertex AI RAG Engine so classification and severity are grounded in each device model's rated specifications.
- Designed the **PostgreSQL schemas** and built the **FastAPI REST** layer for incident, sensor and LLM-inference data.
- Contributed to refining the **on-device anomaly detection model** (GRU encoder with a 1-D convolutional forecast decoder) over the project's duration.

## Team

Four-person senior design team, Computer Engineering, UNC Charlotte.

## What is not in this repository

Source code, model weights and thresholds, training and validation data, sensor recordings, cloud project identifiers and endpoints, sponsor documentation and device datasheets are all intentionally omitted.
