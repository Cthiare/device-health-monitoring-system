# Lessons learned

[← Back to README](../README.md)

The principles that shaped the design, and the reasoning behind them.

<!-- AUTHOR: add 2-3 short personal stories here (a bug that took a week, a decision you reversed, something you would do differently). They are what make this page credible to a reader or interviewer. -->

## Engineering

**Match preprocessing exactly, then test that you did.**
When a model trained in Python runs inside an Android app, the most likely source of "the model is wrong on the phone" is not the model; it is a mismatch in how the two sides prepare data. The design answers it three ways: train on the same raw signal the app feeds, put normalisation inside the model graph, and keep a parity test that fails when the two sides diverge.

**Sensors lie about time.**
Android sensor events arrive late, bunched and at drifting rates, and different sensors disagree. Anything that assumes "one sample every N milliseconds" is wrong on real hardware. Timestamps are the truth; resample from them.

**Do not invent data.**
When the device had no rotation sensor, the right output was empty fields plus a flag, not a plausible default. Same for height estimates, which carry a quality label. Downstream consumers, including an LLM, are only as honest as their inputs.

**Make "unset" different from "zero" on the wire.**
Using optional protobuf fields let us add dozens of fields over months without breaking any app version still in the field.

**Persist before you send.**
The offline queue started as an optimisation and became the backbone. Disk-first, ack-driven deletion and quarantine of bad records made delivery boring, which is the goal.

**Separate protection from presentation.**
Monitoring should not depend on a UI session being fresh. Splitting "someone is signed in" from "this session is still valid" removed an entire class of silent gaps in coverage.

**Keep the core free of the platform.**
Because the detection logic has no Android dependencies, its tests run on a laptop in seconds. The few Android-specific classes are thin.

## Machine learning

**Unsupervised was the right call for scarce, unlabelled damage.**
We could measure false-alarm rate on abundant normal data long before we had a meaningful set of real damage events. Calibrating on what we *could* measure kept the project honest.

**Small is a feature.**
A tiny model scoring in well under a millisecond means detection can run constantly at negligible cost, and it only runs when a trigger fires.

**Pair the model with physics.**
The anomaly score says *unusual*; free-fall time, impact speed and pulse statistics say *what* and *how bad*, and they are interpretable. Combining the two gave the cloud far better evidence than either alone.

**Plan for recalibration.**
Thresholds from a modest validation set are a starting point. Model metadata, model hash on every result and selectable operating points made it cheap to retune.

## Cloud and LLM

**Ground the model.**
RAG over the device's real specifications turned "this sounds severe" into "this exceeds the rated limit for this model", which is both more useful and checkable.

**Give the LLM measurements, not signals.**
Handing it summarised physics and quality labels is cheaper, more reliable and easier to evaluate than handing it raw sensor streams.

**Put the contract in one place.**
Defining the dashboard's JSON shape in a database view, and the device contract in a protobuf schema, meant each interface had exactly one definition to keep right.

## Team

**Agree on interfaces early, then work in parallel.**
A written device-to-cloud contract lets mobile, ML and cloud work proceed independently and meet in the middle.

<!-- AUTHOR: add how your four-person team actually split the work and communicated. -->
