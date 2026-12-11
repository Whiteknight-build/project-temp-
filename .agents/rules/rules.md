---
trigger: always_on
---

# Engineering Rules — SOTA Metro Kinematics & Telemetry

These rules are mandatory for every design, implementation, refactor, and review in this repository.

## 1. Scope & Quality Standard
1. **Domain-only focus:** Direct all effort toward sensor fusion, kinematic estimation, stop/start edge timing, track/spatial mapping, data integrity, and test verification. Never add unrequested UI/UX features or visual polish.
2. **Zero shortcuts:** Reject quick hacks, swallowed exceptions, duplicated math, undocumented magic thresholds, or "good enough for now" heuristics. If a design choice introduces drift, race conditions, or boundary fragility, fix the architecture.
3. **Pure core / thin Android shell:** All mathematical models, signal filters, coordinate transforms, stop/start detectors, track-state estimators, replay engines, and exporters MUST live in pure, deterministic Kotlin (zero `android.*` imports) and/or pure Python so every algorithm runs identically on offline trace logs and JVM/Python unit tests. Android `Service` / `Activity` classes are thin hardware and lifecycle adapters only.

## 2. Non-GPS Underground-First & Route-Constrained Rules
1. **GPS-optional operation:** Stop detection, start detection, speed estimation, hop timing, and station progression MUST operate fully offline without GPS/GNSS (underground-capable). GPS fixes, when present outdoors, are strictly auxiliary/opportunistic and MUST be gated by freshness, accuracy, and uncertainty.
2. **Exploit corridor invariants:** Always model the metro network as an explicit directed corridor graph with known origin $S_0$, ordered station sequence $[S_0, \dots, S_N]$, and exact inter-station track chainage distances $D_k$. Never treat straight-line Haversine chord distance between station coordinates as equivalent to curved rail track length without explicit distinction.
3. **Magnetometer-free attitude:** Never use raw magnetometer compass heading (`TYPE_MAGNETIC_FIELD`) to compute device orientation inside metro cars or underground stations. Use magnetometer-free attitude (`TYPE_GAME_ROTATION_VECTOR` or accel+gyro fusion). Magnetic fields may only serve as an auxiliary anomaly/signature feature.

## 3. Disturbance Rejection & Exact Edge-Timing Invariants
1. **Frame-invariant estimation:** Never integrate raw body-frame $(X,Y,Z)$ accelerometer axes or assume fixed phone orientation. Always project acceleration into a gravity-aligned horizontal frame and estimate the train's longitudinal travel axis dynamically.
2. **Mandatory user-motion safeguards:** Every motion, speed, and stop/start estimator MUST explicitly filter or gate out:
   - Walking in the carriage (`TYPE_STEP_DETECTOR` events and $1.4\text{–}2.5\text{ Hz}$ step-cadence energy).
   - Phone pickup, rotation, or pocket shifting (gyroscopic angular-rate $\|\boldsymbol{\omega}\|$ and attitude-delta gates).
   - Transient mechanical shocks (Hampel / MAD / Huber outlier suppression).
3. **Dual-observable stop/start edge timing:** Never equate confirmation latency with the physical stop/start timestamp. Confirm transitions causally with hysteresis, then refine the exact wheel-stop ($t^{\text{stop}}_k$) and wheel-start ($t^{\text{start}}_k$) timestamp retrospectively on the monotonic buffer using both low-frequency longitudinal kinematics and high-frequency bogie/rail vibration collapse/onset.
4. **Closed-loop physical conservation:** Between confirmed station stops $(S_k, S_{k+1})$, apply Zero-Velocity Updates ($v = 0$ at rest) and the known-distance constraint ($\int_{t^{\text{start}}_k}^{t^{\text{stop}}_{k+1}} v(t)\,dt = D_k$) to eliminate unbounded accelerometer bias/scale drift. Report exact hop duration $\Delta t_k$, dwell duration, and $\bar{v}_k = D_k / \Delta t_k$.

## 4. Clock Monotonicity & Dimensional Consistency
1. **Single monotonic nanosecond timebase:** Every duration, sample `dt`, integration step, stop/start edge, and hop time MUST be derived from monotonic `elapsedRealtimeNanos` (`Long` ns). Calibrate `SensorEvent.timestamp` to `SystemClock.elapsedRealtimeNanos()` at session start. Never use `System.currentTimeMillis()` for kinematics or timing.
2. **Explicit SI units everywhere:** Every variable, data-model field, JSON key, and config constant MUST include explicit unit semantics (`_ns`, `_ms`, `_s`, `_m`, `_mps`, `_mps2`, `_rad`, `_radps`, `_hpa`). Never mix `km/h` with `m/s`, `ms` with `ns`, or degrees with radians without explicit conversion helpers audited via `dimensional-analysis`.

## 5. Geospatial Precision & Single Source of Truth
1. **Canonical station & track database:** Maintain station metadata, coordinates, and inter-station track distances $D_k$ in a single authoritative JSON asset consumed consistently by Kotlin, Python, and analysis tools. Never maintain divergent hardcoded copies.
2. **Numerical geodesic safety:** Spherical Haversine MUST clamp `a` into `[0.0, 1.0]` before `sqrt`, guard identical points and `NaN`/`Inf`, and avoid IEEE-754 boundary regressions at exact radii. Use WGS-84 / `EPSG:32643` (UTM Zone 43N) for metric calibration and planar geometry in Ahmedabad–Gandhinagar (`crs-and-reprojection`, `proj`, `geodata-qaqc`).

## 6. Concurrency, Persistence & Data Integrity
1. **Single serialized event sequence:** All writes to `events.jsonl` for a session MUST share a single thread-safe monotonic sequence allocator (`AtomicLong` + serialized writer/`fsync`). Never allow `MainActivity`, `CaptureService`, or any worker to maintain separate sequence counters.
2. **Append-only Schema-2 integrity:** Preserve append-only `events.jsonl` durability (`flush` + `fd.sync()`), preserve raw sensor/marker provenance alongside derived estimates, and ensure `ReplayEngine` / `replay.py` never pass corrupted or out-of-order logs as trusted.
3. **Main-thread safety:** Never perform file I/O, `fsync`, JSONL replay, or heavy DSP on Android's main/UI thread. Keep `SensorManager` callback paths allocation-light and offload persistence/processing off-thread.

## 7. Verification, Parity & Git Pull-Request Rules
1. **TDD & root-cause discipline:** Follow `systematic-debugging` (root cause before any patch) and `test-driven-development` (failing test before production code).
2. **Adversarial & property-based test coverage:** Every change to estimators, detectors, geodesics, or replay MUST be verified against:
   - Property-based invariants (`property-based-testing`: boundary monotonicity, round-trip serialization, conservation of distance $D_k$, Kotlin–Python oracle parity).
   - Adversarial synthetic sensor traces: normal metro run, passenger walking while stopped/moving, phone rotation/pocket pick-up, short dwell (< 8 s), mid-track signal halt, and full underground GPS blackout.
3. **Cross-language parity:** Shared algorithms, schemas, constants, and CSV/replay contracts MUST stay identical across Kotlin and Python and pass both test suites after the final edit.
4. **Pull-request discipline:** Never commit or push directly to `main`. All changes MUST be developed on a dedicated branch in the personal fork and submitted as a pull request targeting `UtsavKachhadia/project-temp-:main`.
