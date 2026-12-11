# Engineering & Physical System Learnings (`in.metroroute.recorder`)

**Scope:** Consolidated post-mortem and architectural learnings extracted from auditing `imports/metro-survey-recorder/collector/` against the SOTA offline, non-GPS metro telemetry mission defined in [`AGENTS.md`](./AGENTS.md) and [`.agents/rules/rules.md`](./.agents/rules/rules.md).

> **Key Domain Correction (Dwell Time Baseline):**
> Prior test assumptions and notes assumed station dwells could be as short as `< 8 s` (and `PossibleStopDetector` uses a `10 s` threshold). **In reality, metro station dwells on this network are never 8 s — the minimum station dwell is at least `20 s`.** Every timing model, state machine, and station-vs-halt classifier must reflect this $\ge 20\text{ s}$ physical baseline, as detailed in Parts I and II below.

---

## Quick Index

1. [Part I — Physical System Learnings](#part-i--physical-system-learnings)
2. [Part II — Flaws We Had in Understanding the Physical System](#part-ii--flaws-we-had-in-understanding-the-physical-system)
3. [Part III — Software & Engineering Learnings](#part-iii--software--engineering-learnings)
4. [Summary Checklist: Failure → Corrected Invariant](#summary-checklist-failure--corrected-invariant)

---

## Part I — Physical System Learnings

These are ground-truth physical realities of the 54-station Ahmedabad–Gandhinagar Metro network, railcars, passenger behavior, and mobile hardware sensors that dictate how estimation algorithms must work.

### 1. Train Kinematics & Dwell Structure
- **1D Corridor Constrained Motion:** A metro train does not roam freely in 2D space. It travels along a fixed, known ordered station sequence $[S_0, S_1, \dots, S_N]$ with known inter-station track lengths $D_k$ between consecutive stations $S_k \to S_{k+1}$.
- **Closed-Loop Hop Conservation:** Every valid inter-station hop $k$ obeys hard physical boundary conditions:
  $$v(t^{\text{start}}_k) = 0, \qquad v(t^{\text{stop}}_{k+1}) = 0, \qquad \int_{t^{\text{start}}_k}^{t^{\text{stop}}_{k+1}} v(t)\,dt = D_k$$
  This closed-loop integral constraint enables bias-compensated velocity integration and fixed-interval smoothing (e.g., ZUPT + RTS smoother) to eliminate inertial drift without GPS.
- **Minimum Station Dwell ($\ge 20\text{ s}$) vs. Mid-Track Signal Halts (`TRACK_HALT`):**
  - Actual station stops involve deceleration, stopping, door opening, boarding/alighting, door closing, and departure traction, lasting **at least `20 s`** (`t_dwell >= 20 s`).
  - Stops shorter than `20 s` (e.g., `5–15 s` waits for signal clearance or junction spacing) are **mid-track halts (`TRACK_HALT`)**, not station dwells.
- **Decoupled Dual-Observable Signatures at Wheel-Stop & Wheel-Start:**
  - *Low-frequency longitudinal kinematics (`< 0.8 Hz`):* Sustained braking/traction ramps (`5–25 s`) establish direction, macro velocity change, and stationary zero-velocity plateaus.
  - *High-frequency bogie/rail vibration envelope:* Mechanical track-rail vibration collapses almost instantaneously at physical wheel-stop ($t^{\text{stop}}_k$) and spikes immediately at wheel-start ($t^{\text{start}}_k$), giving sub-second edge timing resolution unaffected by passenger swaying or GPS filtering lag.

### 2. Corridor Topology, Curved Track Lengths ($D_k$), and Platform Geometry
- **Network Scale (Observed 54-Station Dataset):** Across `North-South` (Red, 15 stations), `East-West` (Blue, 18 stations including `Old High Court`), `Phase 2 Main` (Yellow, 21 stations including `Motera Stadium`), and `Phase 2 Branch` (Violet, 3 stations including `GNLU`), there are **53 consecutive intra-line corridor hops**.
  - Straight-line Haversine chord spans across those 53 hops range from **`578 m`** (`Jivraj Park` $\to$ `Rajiv Nagar`) to **`2,495 m`** (`PDPU` $\to$ `GIFT City`), with a mean chord span of **`1,163 m`**.
- **Chord $\ne$ Track Distance:** Real rail tracks curve around arterial roads, junctions, and river crossings, so actual rail chainage $D_k$ is systematically greater than or distinct from straight-line WGS-84 chord distance.
- **Platform & Train Length vs. Point Centroids:** Real Ahmedabad Metro trains and station platforms span roughly **`~135 m`** end-to-end. A passenger sitting in the front or rear carriage sits `50–68 m` from the station midpoint.
- **Multi-Line Interchange Geometry:** Interchanges (`int-old-high-court`, `int-motera-stadium`, `int-gnlu`) connect two corridors via distinct platforms/levels; stopping at an interchange does not uniquely determine which line the train is on from static coordinates alone.

### 3. Underground RF Blackouts, Magnetic Distortion & Auxiliary Cues
- **Underground Tunnel Blackouts:** Four East–West Blue Line stations (`ew-shahpur`, `ew-gheekanta`, `ew-kalupur-rly`, `ew-kankaria-east`) are underground (`layout = "Underground"`), where `GPS_PROVIDER` experiences complete signal loss.
- **Elevated Viaduct / Roof Multipath:** Even at elevated stations, concrete/steel station roofs and adjacent structures cause `15–30 m` GPS position jumps, stale cached fixes, and smoothed/lagging GPS Doppler speeds (`speedMps`).
- **Ferromagnetic & Electromagnetic Corruption:** Steel railcars, DC third-rail traction currents, and station power equipment heavily distort raw `TYPE_MAGNETIC_FIELD` vectors, rendering magnetometer-fused heading/yaw unreliable inside metro trains. Attitude estimation must be **magnetometer-free** (`TYPE_GAME_ROTATION_VECTOR` or gyro+accel fusion), relegating magnetic readings to auxiliary signature detection only.
- **Barometric Pressure Signatures:** `TYPE_PRESSURE` captures tunnel-portal piston pressure waves and underground-vs-elevated altitude/ventilation transitions as auxiliary underground context.

### 4. Passenger Body Motion & Device-Handling Physics
- **Unconstrained Phone Pose:** Passengers hold phones in hand, tilt them to read, place them in pockets/bags, or shift seats. Device body-frame axes $(X, Y, Z)$ rotate arbitrarily relative to the train's travel axis.
- **Superimposed Human Disturbances:** Carriage/platform walking introduces hardware step impulses (`TYPE_STEP_DETECTOR`) and periodic energy in the **`1.4–2.5 Hz`** gait cadence band; phone pickups/rotations produce high angular rates $\|\boldsymbol{\omega}\|$ and attitude quaternion jumps; bag drops and door slams inject sharp mechanical impulse outliers.

---

## Part II — Flaws We Had in Understanding the Physical System

These are the specific flawed physical assumptions embedded in the existing codebase (and corrected from earlier baseline assumptions).

### 1. Flaw: Assuming Short Station Dwells (`~8 s`) Instead of Minimum `20 s` Station Dwell
- **What was assumed earlier:** Prior test assumptions and notes treated `< 8 s` dwells as valid station stops that `PossibleStopDetector` (`minSpanNs = 10 s`) might miss, and tuned heuristics around short `< 10 s` station dwells.
- **Why that was wrong:** On this metro system, **stations never have an 8 s dwell — the minimum real station dwell is at least `20 s`**.
- **What we learned from correcting this:**
  1. **Natural Station vs. Signal-Halt Filter:** Any detected zero-velocity pause lasting `< 20 s` can be reliably treated as a mid-track signal/traffic halt (`TRACK_HALT`) rather than a station stop, preventing brief stops from advancing the station index $k \to k+1$ out of sync with `[S_0, ..., S_N]`.
  2. **Why `minSpanNs = 10 s` Still Fails Even with `>= 20 s` Dwells:**
     - **Edge timing vs. confirmation:** Even if a dwell lasts `20–35 s`, waiting `10 s` to confirm does not tell you the physical wheel-stop ($t^{\text{stop}}_k$) or wheel-start ($t^{\text{start}}_k$) unless you store a monotonic ring buffer and scan back to the true kinematic/vibration edge.
     - **Partial canopy/tunnel dropouts:** If GPS drops out or jumps `> 25 m` during half of a `20 s` dwell, the surviving unbroken GPS window shrinks below `10 s`, still dropping the station stop.
     - **Mid-track ZUPT requirement:** Even though `< 20 s` halts are `TRACK_HALT`s (not stations), an IMU velocity integrator **must still detect `< 20 s` halts** so it can apply Zero-Velocity Updates (ZUPT) during the pause instead of letting accelerometer bias integrate fake distance while stationary, while using the `< 20 s` duration + cumulative chainage $s(t) \ll D_k$ to avoid indexing a station.

### 2. Flaw: Treating GPS as Primary Truth & Assuming Graceful Silence Underground
- **Code reality:** `CaptureService.kt` (`L108-122`) registers **only** `LocationManager.GPS_PROVIDER` (`2000 ms` interval) and zero `SensorManager` listeners.
- **Physical failure:** Underground (`ew-shahpur` to `ew-kankaria-east`), GPS stops firing completely. Worse, `CaptureService` (`L140-159`) only updates `_currentStationMatch` and `latestSnapshot` inside `onLocationChanged`. When GPS goes silent on tunnel entry, `_currentStationMatch` **stays frozen on the last elevated station**, so [MainActivity.handleMarkNow](file:///e:/Projects/metro_data_collection/imports/metro-survey-recorder/collector/app/src/main/java/in/metroroute/recorder/MainActivity.kt#L271-L293) tags every underground `MARK NOW` press with the wrong pre-tunnel station and stale GPS coordinates.

### 3. Flaw: Equating GPS Speed Threshold Crossing & Confirmation Latency with Wheel-Stop / Wheel-Start
- **Code reality:** In `PossibleStopDetector.kt` / `detector.py`, stop `onsetElapsedRealtimeNs` is simply `anchor.sourceElapsedRealtimeNs` — the first GPS fix with `speedMps <= 1.5 m/s` (`5.4 km/h`) or `null`. Start (`StopRearmed`) fires only after `>= 2` fixes over `>= 5 s` with `speedMps >= 3.0 m/s` (`10.8 km/h`) or `dist > 75 m`, and logs `rearmElapsedRealtimeNs` at the **confirmation** sample (`L179-188`).
- **Physical failure:**
  - `1.5 m/s` + GPS velocity lag + 2 s polling means `onset` does not coincide with physical wheel-stop.
  - `StopRearmed` fires **~7–15+ s after physical wheel-start**, and does not even record a departure onset timestamp.
  - `ReplayEngine.kt` (`L95-106`), `replay.py` (`L107-122`), and `csv_export.py` (`L55-107`) ignore `stop_rearmed` completely, dropping all start times, dwell durations, and hop travel times $\Delta t_k$.

### 4. Flaw: Assuming Distance (`dist > 75 m`) Without Velocity Implies Movement
- **Code reality:** `PossibleStopDetector.hasMovementEvidence` (`L197-202`, Python `L247-256`) returns `true` whenever `dist > 75.0 m` from `lastStopAnchor`, **even when `speedMps == 0.0`**.
- **Physical failure:** If the detector latches at elevated Station A, loses GPS inside an underground tunnel, skips underground Station B, and reacquires GPS while **already stationary (`v = 0`) at downstream Station C**, `dist > 75 m` is true — so stationary fixes at Station C trigger a **false `StopRearmed` for Station A** instead of detecting the stop at Station C.

### 5. Flaw: Modeling a ~135 m Station & Multi-Line Interchange as a Single 50 m Point Circle
- **Code reality:** `StationProximityDetector` (`L14, L30-48`) checks every station as an independent `<= 50.0 m` point circle around a single centroid, and `CaptureService` (`L168`) logs `match.station.primaryLine.displayName`.
- **Physical failure:**
  - Front/rear cars (`50–68 m` from center, plus `15–30 m` GPS error) sit outside `50.0 m` and return `null` even while parked at the platform.
  - Secondary-line riders passing through interchanges (`Old High Court`, `Motera Stadium`, `GNLU`) get mislabeled with `primaryLine` (e.g., East–West Blue Line tagged as `North-South Corridor`).

### 6. Flaw: Ignoring Curved Track Length $D_k$, Route Sequencing, and Projected Metric Geometry
- **Code reality:** Stations are stored as a flat unordered-by-graph list of 54 WGS-84 coordinates (`MetroStationRepository.kt`, `metro_stations.py`, `ahmedabad_metro_stations.json`) with zero directed edges, zero origin/destination selection in `MainActivity.kt` (`etRideNote` is free text only), and zero track distances $D_k$. All geometry uses spherical Haversine (`R = 6,371,000 m`) with no local projected CRS (`EPSG:32643`, UTM Zone 43N).
- **Physical failure:** Without known origin $S_0$, station sequence, and curved track $D_k$, the app cannot enforce $\int v\,dt = D_k$, index underground stations by cumulative distance $s(t)$, or compute $\bar{v}_k = D_k / \Delta t_k$.

### 7. Flaw: Treating Raw Phone Measurements as Rigidly Attached to the Train
- **Code reality:** No gravity projection (`GAME_ROTATION_VECTOR`), no dynamic train-axis projection ($\hat{\mathbf{u}}_{\text{train}}$), no step/gait filtering (`TYPE_STEP_DETECTOR`, `1.4–2.5 Hz`), no gyroscopic rotation gate, no impulse shock filter, and `isValidFix` never checks `loc.mock == true` or `speedAccuracyMps`.
- **Physical failure:** A passenger walking across a carriage or platform (`> 1.5 m/s` or `> 25 m` inside a `135 m` station) or rotating/pocketing the phone breaks stop anchoring or injects fake motion.

---

## Part III — Software & Engineering Learnings

Concrete engineering, concurrency, lifecycle, numerical, parity, and build defects uncovered in the codebase.

### 1. Concurrency, Sequence Allocation & Log Durability
- **Dual Independent `currentSeq` Race (`MainActivity.kt:52,198,299,360,432,462` vs. `CaptureService.kt:55,175,210,233`):**
  - `MainActivity` starts `currentSeq = 0` (`1L` on `session_started`) and `CaptureService` starts an independent `currentSeq = 1` (also never reset if the service instance is reused).
  - Both increment `++currentSeq` non-atomically inside `launch(Dispatchers.IO)` (multi-threaded pool) *before* entering `EventStorage.appendEvent`.
  - **Result:** Duplicate and out-of-order `seq` numbers (`1, 2, 2, 3...`) immediately trip `seq != expectedSeq` in `ReplayEngine.kt:78`, marking `isTrusted = false` and causing `ZipExporter.kt:50` (`if (replayResult.isTrusted && ...)`) to **omit `markers.csv` from the exported ZIP**.
  - **Learning:** Sequence allocation and file append MUST belong to a single shared `AtomicLong` + single serialized writer actor/dispatcher per session.
- **Broken Instance-Level `@Synchronized` Lock (`EventStorage.kt:32-49`):**
  - `appendEvent` is marked `@Synchronized`, which locks on `this` (`EventStorage` instance), yet `MainActivity` and `CaptureService` instantiate **separate** `EventStorage(this)` objects — providing zero mutual exclusion between UI and service writes to the same `events.jsonl`.
- **Candidate Reset Speed-Bypass Bug (`PossibleStopDetector.kt:102-114`, `detector.py:148-159`):**
  - Empty-list initialization checks `speedMps > maxSpeedMps`, but `gapNs > maxGapNs` and `dist > maxDistanceM` reset branches unconditionally execute `candidateSamples = [loc]`, allowing a `20 m/s` cruising fix to become a stationary anchor; combined with `speedMps == null` passing checks and `candidateSamples.first()` anchor pinning, candidate state is fragile.
- **Weak Replay Validation (`ReplayEngine.kt`, `replay.py`):**
  - Neither engine validates monotonic `record_elapsed_realtime_ns` or lifecycle ordering (events after `session_ended`, `session_started` first), nor required payload fields (`optLong` silently defaults missing timestamps to `0L`). In Python, `seq != expected_seq` accepts boolean `True` because `bool` subclasses `int`.

### 2. Android Threading, ANR Risks & Lifecycle Bugs
- **Main-Thread Synchronous Disk I/O (`MainActivity.kt:181-185` -> `EventStorage.kt:27-30`):** `btnSavedSessions` calls `storage.listSessions()` directly on the Main thread (`mkdirs()`, `listFiles()`, `isDirectory`, `lastModified()`), and ignores `fragment_sessions.xml` / `item_session.xml` by exporting only the latest session.
- **Main-Thread Binder IPC (`MainActivity.kt:73-76`):** `createDocumentLauncher` calls `contentResolver.openOutputStream(uri)` inside `lifecycleScope.launch` (Main dispatcher) before `ZipExporter.exportSessionZip` switches to `Dispatchers.IO`.
- **$O(N^2)$ Full-Log Re-Read & Cross-Thread List Race (`MainActivity.kt:315-335, 367`):** `refreshRecordsFromStorage()` re-reads and re-parses the entire `events.jsonl` on every marker/stop without serializing reads; `endActiveSession()` reads `recordsList.size` from `Dispatchers.IO` while `recordsList` is mutated on `Dispatchers.Main` (`ConcurrentModificationException` risk); `RecordAdapter` calls `notifyDataSetChanged()`.
- **Activity Recreation & Service State Leaks (`MainActivity.kt:139-151, 453-475`, `CaptureService.kt:252-258`):**
  - `MainActivity.onCreate` unconditionally calls `showReadyScreen()` and loses `activeSessionId` / service UI on screen rotation without rebinding.
  - `MainActivity.onStop()` in `MANUAL_ONLY` mode logs `ui_left_foreground` without actually terminating/ending the session.
  - `CaptureService.stopCapture()` clears `activeSessionId` and `_currentStationMatch`, but fails to clear `latestSnapshot` or reset `currentSeq`.
- **Main-Looper Callback Execution (`CaptureService.kt:112-117, 124`):** `requestLocationUpdates` has no `Looper` argument, dispatching callbacks on the Main thread. Safe only for light in-memory 54-point checks today; high-rate `SensorManager` callbacks (`50–100 Hz`) **must** run on a dedicated background `HandlerThread` / off-main worker.

### 3. Single Source of Truth, Duplicated Math & Kotlin–Python Parity Drift
- **Triplicated Station Database:** Identical 54 stations are hardcoded separately in `MetroStationRepository.kt`, `metro_stations.py`, and `ahmedabad_metro_stations.json`; neither runtime loads the JSON asset.
- **Duplicated & Unclamped Haversine (`PossibleStopDetector.kt:207-216`, `detector.py:13-23`):** Both re-implement Haversine instead of reusing `GeoDistance` / `station_detector.py`, omitting `[0.0, 1.0]` clamping before `sqrt(1.0 - a)` (which raises Python `ValueError: math domain error` at antipodes if rounding exceeds `1.0`), identical-point short-circuits, and `NaN`/`Inf` guards.
- **Redundant Distance Loop & Inverted Radius Precedence:** `StationProximityDetector.kt` duplicates its validation/loop logic 3 times and evaluates `haversineMeters` twice per matched station (`isWithinDistance` + `L40`). Worse, `MetroStationRepository.findNearestStation` (`L591`) prefers `station.radiusMeters` over `thresholdMeters`, while `StationProximityDetector.findNearestStation` (`L61`) prefers `thresholdMeters` over `station.radiusMeters`.
- **Kotlin ↔ Python Contract Drift:**
  - Missing `anchor_lat`/`anchor_lon` on `possible_stop` exports as `0.000000000` (Null Island) in `ReplayEngine.kt:202-203` vs. `""` in `csv_export.py:99-100`.
  - Both hardcode fake `provider = "detector"`, `accuracy_m = "<=30.0"`, `age_ms = "0"`, `freshness = "FRESH"` and omit `speed_mps` / `speed_accuracy_mps` from `markers.csv`.
  - `detector.py:is_valid_fix` defaults missing `source_elapsed_realtime_ns` / `age_ms` to `0` (and throws `TypeError` on `None` values), while Kotlin rejects `null`.
  - `EventEnvelope` uses `TimeZone.getDefault().rawOffset / 1000` instead of `getOffset(recordEpochMs) / 1000`.
  - `maxAgeMs = 5000` is a hardcoded literal instead of a `DetectorConfig` field.

### 4. Numerical Precision & Boundary Sensitivity
- **IEEE-754 Exact-Boundary Failures (`4` of `5` Failing Python Tests):**
  - Running `py -3.11 -B -m unittest discover -s imports\metro-survey-recorder\collector\app\src\test\python -v` produced **`24` tests: `19` passed, `4` failed, `1` error**.
  - `destination_coordinate(..., 50.0)` followed by `haversine_distance_m` produces `50.00000000012554` to `50.00000000278645 m` (~`2.8 nm` over `50.0`), failing strict `dist <= 50.0` in `test_exact_boundary_threshold_49_99_vs_50_00_vs_50_01` and trajectories 1–3.
  - **Learning:** Never test or enforce strict zero-epsilon equality on inverse/forward spherical trigonometry round-trips; perform local metric geometry in a projected CRS (`EPSG:32643`) and enforce explicit floating-point tolerances.

### 5. Build System & Test Infrastructure Gaps
- **Broken Chaquopy 15 DSL (`app/build.gradle.kts:24-29`):** Places `python { ... }` / `pip { ... }` inside `android.defaultConfig` instead of top-level `chaquopy { defaultConfig { ... } }` required by `com.chaquo.python` `15.0.1`, breaking Gradle configuration; meanwhile, Chaquopy is never invoked anywhere in Kotlin.
- **Missing JVM Test JSON Support & Gradle Wrapper:** `StationProximityDetectorTest.kt` (`L377-520`) uses `org.json.JSONObject` inside `src/test/java`, while `app/build.gradle.kts` (`L69-71`) declares only `junit:junit:4.13.2` (no `org.json:json` test dependency or `testOptions`), and `collector/` ships no Gradle wrapper (`gradlew`/`gradlew.bat`).
- **Broken Test Fixture (`test_detector.py:90-98`):** `test_latch_and_rearm_cycle` feeds 4 samples at `2 s, 5 s, 8 s, 11 s` (span `9 s < 10 s min_span_ns`), failing its own `is_latched` assertion.

---

## Summary Checklist: Failure → Corrected Invariant

| Failure Area | Root Cause Observed | Corrected SOTA Invariant |
| :--- | :--- | :--- |
| **Underground Blindness** | GPS-only `CaptureService`; frozen `_currentStationMatch` | `50–100 Hz` IMU (`Accel`, `Gyro`, `GAME_ROTATION_VECTOR`, `StepDetector`, `Pressure`); GPS strictly opportunistic & freshness-gated |
| **Station vs. Halt Logic** | Assumed `< 8–10 s` station dwells; GPS `10 s` timer without edge scan | **Station dwell $\ge 20\text{ s}$**; pauses `< 20 s` classified as `TRACK_HALT` (still used for mid-run ZUPT, never advancing station index) |
| **Stop / Start Edge Timing** | Threshold-lag `onset`; `StopRearmed` fires `7–15 s` late & dropped; `dist > 75 m` rearms at `v = 0` | Causal hysteresis confirmation + retrospective buffer scan on **low-freq kinematics + high-freq bogie vibration** for sub-second $t^{\text{stop}}_k, t^{\text{start}}_k$; export & pair both |
| **User Movement & Pose** | Zero orientation, gait, rotation, or shock filters | Gravity-aligned projection + online $\hat{\mathbf{u}}_{\text{train}}$ + `STEP_DETECTOR`/`1.4–2.5 Hz` gait gate + gyro $\|\boldsymbol{\omega}\|$ gate + Hampel/MAD outlier suppression |
| **Speed & Route Constraints** | No origin $S_0$, no station graph, no $D_k$, no velocity integration | Known $S_0 \to [S_0, \dots, S_N]$ graph + canonical JSON DB with curved $D_k$ + closed-loop ZUPT / $\int v\,dt = D_k$ smoother yielding $\Delta t_k$, $t^{\text{dwell}}_k$, $\bar{v}_k$, $v(t)$ |
| **Log Integrity & ANR** | Dual `currentSeq`, 2 `EventStorage` locks, main-thread `listSessions()` / `openOutputStream()` | Single `AtomicLong` + single serialized IO writer; `Main` never blocks on disk or Binder IPC; shared `ReplayEngine` validates monotonic `elapsedRealtimeNanos` & lifecycle order |
| **Geodesics, Build & Tests** | Unclamped duplicate Haversine, `50 m` point circle, broken Chaquopy 15 DSL, 5 failing Python tests | Single clamped geodesic/projected `EPSG:32643` module; fixed `chaquopy {}` DSL + `org.json:json` test dep; property-based + adversarial synthetic traces (`>= 20 s` dwells, `< 20 s` halts, walking, tunnel blackout) |
