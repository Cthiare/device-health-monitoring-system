# Cloud backend

[← Back to README](../README.md)

The cloud side turns a compact, structured incident record into an explained, graded, delivered alert.

```mermaid
flowchart LR
  Dev["Device"] -- "SubmitInferenceBatch<br/>(gRPC, TLS)" --> Ingest["Cloud Run<br/>ingest service"]
  Ingest -- "per-item acks" --> Dev
  Ingest --> DB[("PostgreSQL")]
  Ingest --> Raw[("Cloud Storage<br/>raw batches")]
  Ingest --> Flow["LangGraph<br/>incident workflow"]
  Flow <--> RAG["Vertex AI<br/>RAG Engine"]
  Flow --> Gem["Gemini"]
  Flow --> DB
  Flow --> Push["FCM push"]
  Sched["Scheduled<br/>fleet health run"] --> Flow
  Dash["Web dashboard"] --> Rest["FastAPI REST"] --> DB
```

## 1. Ingest over gRPC

Devices send **batches of incident results** using one RPC. The contract is a Protocol Buffers schema with three groups of fields:

- **Identity and device context:** incident and group IDs, capturing user, device model and ID, rough location.
- **Detection output:** the anomaly score and its ratio to the threshold, which model produced it, and trigger and merge timing.
- **Physical interpretation:** drop height, impact speed, pulse statistics, motion and carry state, sensor-saturation flag, each with enough quality metadata to be weighed rather than trusted blindly.

The server answers with a **per-item acknowledgement**, not just a batch yes or no, so the device can delete exactly the records that were stored and retry the rest. Raw batches are also archived in object storage, organised by capturing user, which gives the team a record of exactly what was received.

gRPC with protobuf was chosen over JSON/REST for the device link because payloads are small and frequent, schemas must evolve without breaking old app versions, and strongly typed contracts catch mismatches at build time on both ends.

## 2. LLM analysis with LangGraph

Each incident runs through a **LangGraph** workflow that orchestrates Gemini. A graph (rather than one big prompt) makes each step explicit, retryable and inspectable:

1. **Retrieve** the relevant specifications for the affected device model from the RAG corpus.
2. **Classify** the incident and **rate its severity**, with the retrieved specs grounding the model's answer.
3. **Summarise** the result in plain language for a non-engineer.
4. **Persist and notify.**

<!-- AUTHOR: replace/extend with the real node-level detail: state schema, any context-assembly step, conditional edges, retry/fallback behaviour, how structured output is validated. The four steps above are the minimum the resume supports. -->

Each incident record the workflow receives already contains the on-device score, the physics measurements and their quality labels (see [On-device detection](on-device-detection.md)), so the model reasons over measured quantities rather than raw sensor traces.

### Grounding with RAG

A language model asked "is a 1.8 m drop bad?" will answer confidently and be wrong for half the device models. So the corpus holds device specification documents (rated drop height, tumble rating, sealing/ingress rating), indexed in **Vertex AI RAG Engine**. The workflow retrieves the passages for *the specific device model that was hit*, and the model is asked to compare the measured event against those limits. The answer cites a spec rather than a vibe, which also makes it auditable.

### Scheduled fleet monitoring

A second LangGraph workflow runs on a schedule rather than per incident. Where the per-incident workflow answers "what just happened to this device?", the scheduled one looks at fleet health over time, which no single event can show.

<!-- AUTHOR: describe what the scheduled run actually checks and what it outputs (e.g. which patterns, which alerts, which tables it reads). -->



## 3. Data model and REST API

The database is **PostgreSQL on GCP**, fronted by a **FastAPI** service.

- **Users:** unique username and email, password stored only as a salted hash, role (admin or user).
- **Events:** one row per incident, with device and model, location, assigned user, damage type, severity, an on-device confidence, a status workflow (new, acknowledged, resolved), a timezone-aware timestamp and the LLM summary.
- **Constraints do real work:** severity and status are check-constrained enums, confidence is bounded, IDs follow a fixed format minted from a sequence, and indexes cover the dashboard's actual queries (by device, by time, by status).
- **An API-facing view** renames columns to the exact JSON keys the dashboard expects, so the frontend contract is defined once, in the database, and the API passes rows straight through.

## 4. Authentication

The design below is from the reference implementation used in the local development stack (see [Testing and validation](testing-and-validation.md)).

- Passwords are hashed with bcrypt; plaintext is never stored or logged.
- Login returns a **short-lived access JWT** and a **refresh token**; the app enforces an absolute session length.
- Login timing does not reveal whether a username exists: an unknown user is checked against a dummy hash so both failure paths cost the same, and both return the same error.
- Queries are parameterised, and test scenarios cover awkward inputs such as apostrophes in usernames.

## 5. Notifications and dashboard

- **Push:** FCM on a per-user topic, so alerts reach the responsible person on whichever device they are using.
- **Dashboard:** a React app showing incidents, severity and status, usable standalone in a browser and embedded in the Android app's Cloud tab.

Next: [Testing and validation](testing-and-validation.md)
