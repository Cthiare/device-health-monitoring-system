# Android app

[← Back to README](../README.md)

A single-activity Kotlin app using Jetpack Compose, structured around one long-lived foreground service. The UI is a window onto what the service is doing, not the thing doing the work.

## Component map

```mermaid
flowchart TB
  subgraph UI["Compose UI"]
    Home["Home: live readout"]
    Log["Datalog: record and export"]
    Hist["History: flagged incidents"]
    Cloud["Cloud: embedded web dashboard"]
    Set["Settings"]
  end

  Svc["Foreground service"]
  Boot["Boot receiver"]
  Repo["Shared state<br/>(StateFlow singletons)"]
  Imp["Impact pipeline"]
  Bat["Incident batcher"]
  Store[("On-disk pending store")]
  Up["Batch uploader"]
  Net["Network monitor"]
  Hdb[("Room: 72 h history")]
  Fcm["FCM service"]

  Boot --> Svc
  Svc --> Imp --> Bat --> Store
  Bat --> Hdb
  Net --> Up
  Store --> Up
  Svc --> Repo --> UI
  Fcm --> UI
```

## The foreground service

Detection must survive the screen turning off, the app being swiped away, and the device rebooting.

- Runs as a **foreground service** with a persistent notification, declared for data-sync and location use.
- A **boot receiver** restarts it after a reboot so monitoring resumes with nobody opening the app.
- A **partial wake lock** is held only while on-device ML is switched on, so the CPU keeps sampling with the screen off.
- On first launch, a permission gate explains and requests what it needs (overlay for alerts, notifications, location) before the rest of the UI is available.

## State and threading

- A small set of app-wide singletons exposes `StateFlow`s (live samples, last event, toggles, logged incidents), and the UI collects from them. The service writes; screens read.
- Sensor handling runs on a dedicated handler thread; uploads and disk I/O run on coroutines. UI state is throttled so a 100 Hz signal does not cause 100 recompositions a second.
- Anything touched by multiple threads is either a fixed-size, allocation-free ring buffer or hidden behind a single owner.

## Offline-first upload

Delivery is designed so a dead zone costs nothing but time.

1. **Persist first.** Each result is serialised to a protobuf file on disk before any network attempt.
2. **Group into incidents.** A batcher collects results belonging to the same physical incident. A batch closes when triggers stop for a few seconds, or when it hits a maximum span, but not while a triggered window is still waiting to be scored.
3. **Send closed batches, oldest first**, one RPC per capturing user, split at a maximum size.
4. **Ack-driven cleanup.** Only items the server accepted are deleted. Items rejected for validation reasons are quarantined so they cannot block the queue. Everything else stays and is retried on a timer or when connectivity returns.
5. **Mark offline captures.** A flag records whether the device had validated internet when the event happened, so the cloud can tell "late" from "live".

## Sessions, roles and background work

- Sign-in yields a short-lived access token plus a refresh token, with a fixed overall session length after which the password is required again.
- The session distinguishes two questions on purpose: *is anyone signed in on this device?* (needed by the service and notifications) versus *is that sign-in still fresh?* (needed only by the screens). So monitoring never stops just because a UI session expired.
- Roles: a regular user sees their own incidents; an admin sees everything recorded on the device.

## Screens

| Tab | Purpose |
|---|---|
| **Home** | Live filtered accelerometer and gyroscope readout and a status header |
| **Datalog** | Record N seconds (or continuously) from the same pipeline and save as CSV to the phone, the cloud, or both. This is how labelled training data was collected, using the exact signal path the model sees in production. |
| **History** | Flagged anomalies from the last 72 hours, grouped into incidents, with the key physics numbers per incident |
| **Cloud** | The fleet web dashboard, hosted in a WebView that survives tab switches |
| **Settings** | ML on/off, alert sound and vibration, theme, feature flags |

## Notifications

Push alerts arrive via Firebase Cloud Messaging on a per-user topic, so an alert follows the person rather than the device. Notification channels are chosen to match the user's sound and vibration preferences (Android fixes those per channel), and messages are dropped if nobody is signed in.

## Engineering notes

- The detection pipeline is plain Kotlin with no Android dependencies in its core classes, which is what makes it unit-testable on a laptop JVM.
- Configuration is split cleanly: *model constants* (sizes, filter taps, thresholds) ship alongside the model file and are parsed at startup, while *app switches* (merge window, alert cooldown) live in code. Swapping a retrained model does not require a code change.

Next: [Cloud backend](cloud-backend.md)
