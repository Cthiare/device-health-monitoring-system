# Architecture

[← Back to README](../README.md)

The system is split into three tiers, and each one exists for a specific reason.

| Tier | Job | Why it lives here |
|---|---|---|
| **Device** | Sense, detect, characterise, queue | Impacts are over in milliseconds and the device may be offline. Detection has to be local, fast and cheap. |
| **Cloud** | Understand, ground, notify | Judging an incident against device specs needs an LLM and a document corpus. That is too heavy and too changeable to ship in an app. |
| **People** | Fleet managers and device users | They need a plain-language answer and a push notification, not raw sensor traces. |

## Incident lifecycle

```mermaid
sequenceDiagram
  participant D as Device
  participant Q as Local queue
  participant S as Cloud Run (gRPC)
  participant A as LangGraph agent
  participant U as Fleet manager

  D->>D: Trigger fires, window completes
  D->>D: Score with GRU, extract physics features
  D->>D: If flagged, show alert and save to local history
  D->>Q: Persist result (protobuf) to disk
  Note over D,Q: Batch closes once the incident goes quiet
  Q->>S: SubmitInferenceBatch
  S-->>Q: Per-result ack (accepted or rejected)
  S->>A: New incident
  A->>A: Retrieve device specs (RAG), classify, rate severity
  A->>U: Push notification (FCM) and dashboard update
```

## Why a two-stage detector

A cheap, always-on first stage decides *whether something happened*. An expensive, occasional second stage decides *what it means*.

- **Stage 1, on device:** a fixed trigger plus a tiny GRU. It runs on every trigger, costs almost nothing, works offline, and keeps raw sensor streams on the device.
- **Stage 2, in the cloud:** an LLM with retrieval over device specifications. It only ever sees events that stage 1 flagged, which keeps cost and latency low and makes the language model's job narrow and checkable.

## Key design decisions

**1. Unsupervised anomaly detection instead of a damage classifier.**
Real damage events are rare and hard to label, whereas normal motion (walking, running, carrying, vehicles, setting a device down) is abundant. The model learns to predict normal motion and anything it cannot predict is anomalous. The alert threshold is calibrated against a chosen false-alarm rate on normal data, which is something we can measure, rather than a recall number on damage data we do not have much of.

**2. The model sees the raw signal.**
The app has two signal paths: a filtered, gravity-compensated one that drives the live display, and a raw one that drives detection. The model was trained on the *unfiltered* signal, so the detection path feeds it exactly that. Matching train and serve preprocessing removes a whole class of "works in Python, fails on the phone" problems. Normalisation is baked into the exported model graph so the app cannot get it wrong.

**3. Timestamps, not sample counts.**
Android sensors deliver events at irregular intervals, with accelerometer and gyroscope on separate clocks. The pipeline resamples each sensor onto a uniform grid using the sensor's own timestamps, and resets cleanly when it sees a gap rather than silently stretching time.

**4. One physical incident, one record.**
A single drop can trigger several times as the device bounces. Triggers close together are grouped under one incident ID, and the cloud sees one coherent incident rather than a burst of near-duplicates.

**5. Offline-first delivery with explicit acknowledgements.**
Results are written to disk before any network attempt. The uploader sends closed batches oldest-first, deletes only the items the server acknowledged, retries on a timer, and quarantines items the server rejects as invalid so one bad record cannot block the queue.

**6. Background monitoring is separate from the UI session.**
Sign-in expires after a fixed period, but protection must not. The service and notification handling only need "someone is signed in on this device"; only the app screens require a still-valid session. Monitoring keeps running after the UI session lapses.

**7. A wire format designed to evolve.**
The Protocol Buffers contract grew from a handful of fields to dozens as the feature set expanded. New fields are `optional`, so "never set" is distinguishable from "zero", which lets old app versions and new servers coexist during rollout. Every result also carries an identifier for the exact model that scored it, so any alert can be traced to a model version.

## Data ownership and privacy

- Raw sensor streams stay on the device; only compact per-incident features and scores are uploaded (recordings are an explicit, opt-in data-collection tool).
- Each result records *who captured it*, independent of who is signed in at upload time, so a queued result is never attributed to the wrong person.
- Users see their own incidents; an admin role sees every incident on the device.

Next: [On-device detection](on-device-detection.md)
