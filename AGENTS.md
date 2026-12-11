# AGENTS.md — Metro Telemetry & Underground Kinematics (`in.metroroute.recorder`)

## 1. Mission & Project Premise

This repository builds a **state-of-the-art (SOTA), offline-first metro transit kinematics and timing system** for the 54-station Ahmedabad–Gandhinagar Metro network (`NORTH_SOUTH` Red, `EAST_WEST` Blue, `PHASE_2_MAIN` Yellow, `PHASE_2_BRANCH` Violet).

### Core Engineering Objective
Measure the **exact physical wheel-stop and wheel-start timestamps**, **station dwell durations**, **inter-station hop travel times**, and **instantaneous/average train speed profiles** along a metro journey — with **non-GPS sensing as the primary source of truth** (mandatory for underground tunnels and dense urban corridors).

### Exploit Known Route Constraints
We are **not** solving unconstrained 2D free-roaming navigation. The estimator operates on a **known 1D topological corridor**:
1. **Known origin station ($S_0$)** and **ordered station sequence** $[S_0, S_1, \dots, S_N]$ (including interchanges `int-old-high-court`, `int-motera-stadium`, `int-gnlu`).
2. **Known exact inter-station track distance ($D_k$)** between consecutive stations $S_k \to S_{k+1}$ along the rail alignment (distinct from straight-line WGS-84 chord distance).
3. **Closed-loop boundary conditions per hop:** $v(t^{\text{start}}_k) = 0$, $v(t^{\text{stop}}_{k+1}) = 0$, and $\int_{t^{\text{start}}_k}^{t^{\text{stop}}_{k+1}} v(t)\,dt = D_k$.

### Project Scope Priority
Our **only concern** is internal architecture, sensor fusion, disturbance rejection, spatial/chainage mapping, timing/kinematic accuracy, log integrity, and verification. Do **not** spend effort on UI/UX styling unless explicitly asked.

---

## 2. SOTA Non-GPS Sensor & Estimation Architecture

### A. Single Monotonic Timebase
- Anchor all `SensorEvent.timestamp`, `Location.elapsedRealtimeNanos`, and manual observations onto a single monotonic `elapsedRealtimeNanos` clock (`Long` nanoseconds).
- Verify and calibrate any HAL sensor clock offset against `SystemClock.elapsedRealtimeNanos()` at session startup.
- Wall-clock `epoch_ms` (`System.currentTimeMillis()`) is metadata only; **never** use it for `dt`, velocity integration, dwell duration, or hop duration.

### B. Underground-First Sensing Stack (`SensorManager`)
- **Primary kinematic sensors (zero GPS dependency):**
  - `TYPE_ACCELEROMETER_UNCALIBRATED` / `TYPE_ACCELEROMETER` (50–100 Hz)
  - `TYPE_GYROSCOPE_UNCALIBRATED` / `TYPE_GYROSCOPE` (50–100 Hz)
  - `TYPE_GAME_ROTATION_VECTOR` (gyro+accel attitude quaternion — **magnetometer-free** so steel railcars, third-rail DC currents, and station transformers do not corrupt orientation)
- **Disturbance & activity sensors:**
  - `TYPE_STEP_DETECTOR` / `TYPE_STEP_COUNTER` (hardware gait impulse flags)
- **Auxiliary underground context sensors:**
  - `TYPE_PRESSURE` (barometric tunnel-portal piston waves and underground vs elevated pressure regimes)
  - `TYPE_MAGNETIC_FIELD` (auxiliary electromagnetic signature only — **never** fuse into yaw/attitude)
- **GPS / GNSS (`LocationManager` / Fused):** Strictly optional/opportunistic (e.g., initial outdoor origin sanity check). Never required for stop/start timing, speed estimation, or station progression.

### C. Frame Normalization & Passenger Disturbance Rejection
Raw device-frame acceleration cannot be integrated directly because passengers hold, pocket, rotate, or walk with the device. The pipeline must enforce:
1. **Gravity-aligned horizontal projection:** Transform specific force into the local level plane via `GAME_ROTATION_VECTOR` before any longitudinal analysis.
2. **Dynamic train-axis estimation ($\hat{\mathbf{u}}_{\text{train}}$):** Estimate the dominant 1D horizontal acceleration axis online (e.g., rolling covariance/PCA over low-gyro traction/braking windows, sign-aligned with forward departure kinematics).
3. **Multi-layer disturbance gating:**
   - **Phone handling / rotation gate:** High angular rate $\|\boldsymbol{\omega}\|$ or rapid attitude quaternion jumps freeze/downweight kinematic integration.
   - **Walking / gait rejection:** `TYPE_STEP_DETECTOR` events and periodic energy in the $1.4\text{–}2.5\text{ Hz}$ human step band reject carriage-walking transients.
   - **Impulse outlier suppression:** Hampel / MAD / Huber filtering suppresses bag drops, door impacts, and seat jolts before integration.
4. **Dual-observable stop/start fusion:**
   - **Low-frequency longitudinal kinematics ($< 0.8\text{ Hz}$):** Sustained traction/braking ramps ($5\text{–}25\text{ s}$) and Zero-Velocity Updates (ZUPT).
   - **High-frequency bogie/rail vibration envelope:** Bandpass RMS energy in track-vibration bands collapses immediately at wheel-stop and rises immediately at wheel-start — immune to slow passenger leaning and critical for sub-second edge timing.

### D. Exact Edge Pinpointing & Constrained Hop Smoothing
- **Causal confirmation + retrospective edge refinement:** Confirm `STOPPED` or `MOVING` online only after persistence hysteresis (preventing false triggers), then scan back across the monotonic ring buffer to pinpoint the true wheel-stop ($t^{\text{stop}}_k$) and wheel-start ($t^{\text{start}}_k$) transition timestamp.
- **ZUPT + known-distance $D_k$ fixed-interval smoothing:** At each confirmed stop pair $(t^{\text{start}}_k, t^{\text{stop}}_{k+1})$, apply closed-loop ZUPT + $\int v\,dt = D_k$ constraint (RTS smoother / bias-compensated integration) to strip accelerometer bias/scale drift, yielding:
  - Hop running time: $\Delta t_k = t^{\text{stop}}_{k+1} - t^{\text{start}}_k$
  - Station dwell time: $t^{\text{dwell}}_k = t^{\text{start}}_k - t^{\text{stop}}_k$
  - Hop average speed: $\bar{v}_k = D_k / \Delta t_k$ and smoothed speed profile $v(t)$
- **Station vs mid-track halt disambiguation:** Track cumulative chainage progress $s(t)$ and its uncertainty against $[D_0, D_1, \dots]$ (plus dwell duration and auxiliary cues) so brief signal halts (`TRACK_HALT`) do not corrupt station indexing.

---

## 3. Repository Layout & Baseline Technical Debt

- `imports/metro-survey-recorder/collector/` — Android app (`in.metroroute.recorder`, Kotlin `1.9.24`, AGP `8.5.2`, `compileSdk = 35`, `minSdk = 30`, Chaquopy `15.0.1` Python `3.11`):
  - `app/src/main/java/in/metroroute/recorder/geo/GeoDistance.kt` — Spherical Haversine (`R = 6,371,000` m), forward geodesics, bounding-box filter.
  - `app/src/main/java/in/metroroute/recorder/data/` — `Models.kt`, `MetroStation.kt`, `MetroStationRepository.kt`, `EventStorage.kt` (`fsync` JSONL), `ReplayEngine.kt`, `ZipExporter.kt`.
  - `app/src/main/java/in/metroroute/recorder/detector/` — `StationProximityDetector.kt`, `PossibleStopDetector.kt`.
  - `app/src/main/java/in/metroroute/recorder/service/CaptureService.kt` & `MainActivity.kt` — Foreground GPS service, manual marker & review flow.
  - `app/src/main/python/` & `app/src/test/python/` — Pure-Python parity modules (`detector.py`, `station_detector.py`, `metro_stations.py`, `replay.py`, `csv_export.py`) and unit tests.
  - `app/src/main/assets/stations/ahmedabad_metro_stations.json` — Reference 54-station JSON dataset.
- `analysis/` — Post-survey correlation (`correlated_trips.json`, `hop-analysis-map.html`).

### Known Defects on Upstream `main` (Must Be Fixed Cleanly)
1. **Dual `currentSeq` race condition:** `MainActivity` (`currentSeq` starting at `0`) and `CaptureService` (`currentSeq` starting at `1` inside `Dispatchers.IO`) write to the same `events.jsonl` with independent non-atomic counters, causing sequence collisions/gaps that fail `ReplayEngine` and omit `markers.csv` in `ZipExporter`.
2. **Broken Chaquopy 15 DSL:** `app/build.gradle.kts` places `python { ... }` / `pip { ... }` inside `android.defaultConfig` instead of top-level `chaquopy { defaultConfig { ... } }`, failing Gradle configuration.
3. **Triplicated station DB & missing chainage:** 54 stations are hardcoded separately in Kotlin, Python, and JSON (`MetroStationRepository` does not load the JSON asset), Phase-2 DB coordinates (`Motera Stadium`–`Koba Gam`) carry systematic `243–508 m` offsets, and exact track chainage distances $D_k$ are absent.
4. **Haversine clamping & detector boundary bugs:** `PossibleStopDetector.haversineDistanceMeters` and `detector.py` omit `[0.0, 1.0]` clamping and `NaN`/same-point guards; `PossibleStopDetector` pins anchor to the first fix and skips the `speedMps > maxSpeedMps` check on gap/distance resets; 5 upstream Python tests fail on `50.0 m` IEEE-754 rounding and a `9 s` vs `10 s` span bug.
5. **No repository `.gitignore`** (local ignores are temporarily in `.git/info/exclude`).

---

## 4. Workspace Skills Routing (`.agents/skills/`)

Activate the relevant skill before working in its domain:

| Skill | When to Activate |
| :--- | :--- |
| `dimensional-analysis` | Auditing/writing kinematic, sensor, clock, or distance formulas (`_ns`, `_ms`, `_s`, `_m`, `_mps`, `_mps2`, `_rad`, `_radps`, `_hpa`). |
| `property-based-testing` | Writing Hypothesis (Python) or jqwik/property tests for geodesic round-trips, ZUPT/integration invariants, JSONL replay, and Kotlin–Python parity. |
| `mutation-testing` | Auditing boundary sensitivity (`<=` vs `<`, hysteresis windows, reset gaps) in detectors and classifiers. |
| `aeon` | Time-series segmentation, change-point detection, and gait-vs-train signal classification on recorded IMU traces. |
| `networkx` | Directed weighted corridor/interchange graph modeling, station sequencing, and track chainage $D_k$ lookups. |
| `crs-and-reprojection`, `proj`, `geodata-qaqc` | WGS-84 vs UTM Zone 43N (`EPSG:32643`) coordinate calibration, Phase-2 DB offset fixes, and spatial QA/QC. |
| `geomaster`, `geopandas`, `shapely`, `jts` | Vector track geometry, linear referencing along corridors, `STRtree` spatial indexing, and multi-trip alignment. |
| `systematic-debugging` | Any timing, sensor, concurrency, replay, or build failure (root cause first, no symptom patches). |
| `test-driven-development` | Implementing any new sensor pipeline, detector, estimator, or bug fix (failing test first). |
| `gradle-kotlin-dsl-doctor`, `testing-setup` | Fixing `build.gradle.kts`, Chaquopy/Gradle wiring, and JVM/instrumented test harnesses. |
| `android-profiler`, `anr-audit-and-fix` | High-rate `SensorManager` CPU/wake-lock/battery profiling and main-thread/ANR audits. |

---

## 5. Build, Test & PR Workflow Commands

- **Python tests (3.11):**
  ```powershell
  $env:PYTHONPATH = "E:\Projects\metro_data_collection\imports\metro-survey-recorder\collector\app\src\main\python"
  py -3.11 -B -m unittest discover -s imports\metro-survey-recorder\collector\app\src\test\python -v
  ```
- **Android / Gradle unit tests (after Chaquopy DSL fix):**
  ```powershell
  Push-Location imports\metro-survey-recorder\collector
  gradle testDebugUnitTest --no-daemon
  Pop-Location
  ```
- **Engineering Rules:** All mandatory invariants are enforced in [rules.md](file:///e:/Projects/metro_data_collection/.agents/rules/rules.md).
- **Git / PR Workflow:** `main` tracks `UtsavKachhadia/project-temp-` and must stay clean. Work on feature branches on the personal fork and submit pull requests to `UtsavKachhadia/project-temp-:main`.
