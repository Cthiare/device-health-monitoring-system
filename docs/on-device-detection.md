# On-device detection

[← Back to README](../README.md)

Everything in this document runs on the phone, on a dedicated sensor thread, with no network.

```mermaid
flowchart LR
  A["Raw accel + gyro events<br/>(own timestamps)"] --> B["Resampler<br/>uniform grid, anti-alias,<br/>decimate"]
  B --> C["Trigger + windower<br/>rising edge, hold-off"]
  C --> D["GRU scorer<br/>score, peak index,<br/>ratio to threshold"]
  C --> E["Feature extraction<br/>physics + context"]
  D --> F["Event builder<br/>alert and merge rules"]
  E --> F
  F --> G["Alert overlay"]
  F --> H["Record for upload"]
```

## 1. Getting a clean signal out of Android sensors

Android delivers sensor events when it feels like it. The accelerometer and gyroscope run at slightly different, drifting rates, each with its own timestamps. A model trained on evenly spaced data cannot be fed that directly.

The **resampler** therefore:

- registers the sensors at the fastest rate the hardware allows, on a dedicated handler thread;
- linearly interpolates each sensor, on its *own* timestamps, onto a uniform high-rate grid;
- applies an anti-aliasing low-pass FIR filter and decimates down to the model's rate (about 100 Hz);
- treats a large timestamp gap or cross-sensor skew as a stream reset instead of smearing it across time.

The output is deliberately minimal: raw acceleration with gravity left in, and angular rate. That matches exactly what the model was trained on.

## 2. Trigger and windowing

Scoring every sample would be wasteful, and most samples are boring. A **trigger** fires on the rising edge of the acceleration magnitude crossing a fixed level. A **hold-off** interval stops one physical event producing a flurry of triggers.

When a trigger fires, the **windower** collects a fixed two-second window: context before the trigger, the trigger sample, and context after. The window is complete one second after the trigger, so scoring happens just after the event rather than during it. The pre-trigger context matters, since what happened *before* the impact (free fall, a throw, being carried) is much of the story.

## 3. The model

- **Architecture:** a small single-layer GRU that forecasts the next step of the 6-channel signal (3 accelerometer, 3 gyroscope). The final design pairs a GRU encoder with a 1-D convolutional forecast decoder.
- **Training:** only on benign motion. The model learns to predict normal movement, so abnormal movement is poorly predicted.
- **Score:** the largest per-sample squared prediction error inside the window, plus the index of the sample where it peaked (which tells us *when* in the window the surprising thing happened).
- **Threshold:** chosen from benign validation windows to hit a target false-alarm rate. The app works with a *ratio* (score ÷ threshold), where 1 or more means "flagged", so thresholds can be retuned without changing the app's logic.
- **Deployment:** exported to ONNX and run with ONNX Runtime. Normalisation lives inside the exported graph, so the app passes raw values and cannot get the preprocessing wrong. The model is small enough that scoring a window takes well under a millisecond.
- **Traceability:** every result carries an identifier for the exact model file that produced it.

## 4. Physics features

The anomaly score says *something unusual happened*. The features say *what*:

| Feature family | How it is derived | Why it matters |
|---|---|---|
| **Free fall** | Acceleration magnitude near zero for a sustained interval | Distinguishes a falling device from a shaken one |
| **Drop height and impact speed** | From free-fall time *t*: height = ½·g·t², speed = g·t | Compare directly with a device's rated drop height |
| **Launch detection** | A hard acceleration just before flight | Separates a *throw* from a *drop*, since a throw's height estimate is not valid |
| **Impact pulses** | Count, timing and peak of distinct hard hits in the window | A bounce sequence differs from a single impact |
| **Delta-v** | Integrated acceleration across the hardest pulse (gravity removed) | A physical measure of how severe the hit was |
| **Sensor saturation** | Whether any axis hit the sensor's range limit near the peak | Tells the cloud when the measured peak is a lower bound |
| **Orientation** | Quaternions from the game rotation vector (gravity removal, start and end pose) | Which way the device was facing when it landed |
| **Pre-trigger state** | Mean motion, stillness duration and tilt in the second before the event | Was the device resting, moving, or already in motion? |
| **Motion context** | Up to ~10 s of history: motion stats, step counter, proximity and light sensors | Labels like *still / walking / vehicle / handling*, and *on a surface / holstered / handheld* |

Two details that took iteration:

- Features that depend on orientation are left **empty** when the device has no rotation-vector sensor, and a flag says so. Inventing values would poison downstream analysis.
- Height estimates carry a **quality label** (good, launch detected, truncated by the window edge, none), so the cloud can decide how much to trust them.

## 5. Alerting and merging

For each flagged window the app shows a full-screen overlay alert straight away (rate-limited so a bounce does not spam the user). Separately, the **event builder** decides what goes to the cloud: triggers within a short merge window become one record that keeps the highest-scoring window and a count of merged events.

## 6. Keeping it cheap

- Fixed-size ring buffers that never allocate on the sensor thread.
- One thread owns the whole pipeline, so merge timing is deterministic and no locks are needed.
- A partial wake lock is held only while detection is enabled.
- Heavy analysis (features, context) runs on a *snapshot* copied from the rings, off the sensor thread.

Next: [Android app](android-app.md)
