# Testing and validation

[← Back to README](../README.md)

An anomaly detector that cannot be tested is a random alert generator. The testing strategy follows the pipeline: prove each stage in isolation, prove the stages together, and prove the phone matches the lab.

## 1. Unit tests, stage by stage

The on-device pipeline is plain Kotlin with no Android dependencies in its core, so its tests run on a laptop JVM in seconds with `gradlew test`. There is a test suite for each stage:

| Stage | What the tests pin down |
|---|---|
| Model metadata | Config parses correctly; the shipped model file matches the hash its metadata declares |
| Resampler | Interpolation, anti-alias filtering, decimation, and correct reset on timestamp gaps |
| Trigger and windower | Rising-edge behaviour, hold-off, window boundaries (pre/post sample counts) |
| Orientation | Quaternion bracketing; no invented orientation when the sensor is absent |
| Free-fall analysis | Height and speed for synthetic falls; launch detection for throws; truncation at window edges |
| Motion classifier | Still, walking, vehicle and handling labels; carry-state logic |
| Feature extraction | Mean, RMS, peak, jerk and the other summary features against hand-computed values |
| Event builder | Alert cool-down, merge rules, highest-ratio window kept |
| Pipeline | End to end, raw events in, alerts and records out |
| Serialisation | Domain objects to protobuf, including the "unset versus zero" optional fields |
| Incident batching | Idle-gap and max-span closing, pending-snapshot holds, user separation |
| Sessions and history | Expiry rules; retention; flagged-only persistence |

Most of these use **synthetic signals with known physics** (a body in free fall for a chosen time, a half-sine impact pulse of a chosen height) so the expected answer is computed on paper, not by running the code under test.

## 2. Parity testing: the phone must match the lab

The model is trained in Python and runs on Android. The classic failure is that both "work" but disagree. A **parity test** replays recorded sensor traces through the Kotlin resampler, windower and ONNX scorer, then compares the resulting windows and scores with the Python reference outputs saved from training. Cases cover both anomalous events (drops, throws, crushes) and benign ones (running, mixed everyday motion).

It guards against preprocessing mismatches between training and the app, and it is one reason normalisation lives *inside* the exported model graph.

## 3. Threshold calibration

The alert threshold is not hand-picked. It is set from the distribution of scores on **benign validation windows** so that a chosen fraction of normal events would be flagged. Several operating points are provided, and the app selects one by key.

An honest limitation we tracked: the benign validation set is small relative to the range of real-world activity, so the threshold should be recalibrated as more everyday triggered data (running, walking, vehicles) is collected. The Datalog recording tool in the app exists to make that collection easy.

## 4. Local development environment

To develop the app and cloud API without touching production, the repo included a **Docker Compose** stack:

- PostgreSQL, initialised from numbered SQL scripts (schema first, then seed data) on first start.
- A small API container exposing health, signup, login and event endpoints.
- Placeholder credentials in a committed example env file, with an explicit rule that they are never reused outside local testing.

Seeded **test scenarios** cover authentication edge cases: happy path, wrong password, unknown user (must be indistinguishable from wrong password), case sensitivity, an apostrophe in a username (checks parameterisation), and a username at the maximum column length.

## 5. What we would add

- Instrumented tests on real hardware across several device models, since sensor rate and range differ between them.
- A replay harness feeding real recorded incidents through the whole cloud workflow to regression-test the LLM's classifications when prompts or models change.

Next: [Lessons learned](lessons-learned.md)
