# Tasks: OBD2 AI Car Diagnostics

**Input**: Design documents from `/specs/001-obd2-ai-diagnostics/`
**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/interfaces.md, quickstart.md

**Tests**: Tests included per Constitution Principle IV (Test-First for Protocol & AI Layers). TDD applied to protocol parsing, PID decoding, and AI context assembly.

**Organization**: Tasks grouped by user story for independent implementation and testing.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization, dependency installation, and folder structure

- [ ] T001 Create Flutter project with `flutter create --org com.ironsoftwaredesign --project-name irondx --platforms android,ios .`
- [ ] T002 Add all dependencies to `pubspec.yaml` per quickstart.md (flutter_riverpod, go_router, flutter_bluetooth_serial, flutter_blue_plus, drift, sqlite3_flutter_libs, flutter_secure_storage, google_generative_ai, tflite_flutter, freezed_annotation, json_annotation, flutter_markdown, build_runner, freezed, json_serializable, drift_dev)
- [ ] T003 [P] Create feature-based folder structure under `lib/` per plan.md project structure (core/, features/connection/, features/dashboard/, features/diagnostics/, features/ai/, features/trips/, features/vehicle/, features/settings/, shared/)
- [ ] T004 [P] Configure Android permissions in `android/app/src/main/AndroidManifest.xml` (BLUETOOTH, BLUETOOTH_ADMIN, BLUETOOTH_SCAN, BLUETOOTH_CONNECT, ACCESS_FINE_LOCATION, INTERNET) and set minSdkVersion 26 in `android/app/build.gradle`
- [ ] T005 [P] Configure iOS permissions in `ios/Runner/Info.plist` (NSBluetoothAlwaysUsageDescription, NSBluetoothPeripheralUsageDescription, NSLocationWhenInUseUsageDescription) and set minimum deployment target iOS 14.0
- [ ] T006 [P] Create app theme in `lib/shared/theme/app_theme.dart` with dark and light themes
- [ ] T007 [P] Create error types and failure classes in `lib/core/errors/failures.dart` (TransportException, Elm327Exception, PidNotSupportedException, AiProviderException, ModelLoadException)
- [ ] T008 Configure GoRouter with initial routes in `lib/shared/routing/app_router.dart` (connection, dashboard, diagnostics, ai_chat, trips, vehicle_profile, settings)
- [ ] T009 Create `lib/app.dart` with ProviderScope and MaterialApp.router using GoRouter and app theme
- [ ] T010 Update `lib/main.dart` entry point to launch App widget

**Checkpoint**: App compiles and runs on Android and iOS showing an empty shell with navigation.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that ALL user stories depend on — Transport abstraction, ELM327 protocol, PID decoder, and database

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

### Transport Abstraction

- [ ] T011 Define `TransportType` enum and `TransportConnectionState` enum in `lib/features/connection/domain/transport.dart`
- [ ] T012 Define abstract `Transport` interface in `lib/features/connection/domain/transport.dart` with connect(), disconnect(), write(), dataStream, connectionState, isConnected, type
- [ ] T013 [P] Implement `BluetoothClassicTransport` in `lib/features/connection/data/transports/bluetooth_classic_transport.dart` using flutter_bluetooth_serial
- [ ] T014 [P] Implement `BleTransport` in `lib/features/connection/data/transports/ble_transport.dart` using flutter_blue_plus
- [ ] T015 [P] Implement `WifiTransport` in `lib/features/connection/data/transports/wifi_transport.dart` using dart:io Socket (default 192.168.0.10:35000)
- [ ] T016 [P] Create `MockTransport` in `test/features/connection/data/mock_transport.dart` for adapter-free testing with configurable responses

### ELM327 Protocol

- [ ] T017 Write unit tests for ELM327 protocol initialization and command parsing in `test/features/connection/data/elm327_protocol_test.dart` (test ATZ, ATE0, ATSP0 sequence, timeout handling, error responses "NO DATA", "UNABLE TO CONNECT", "?")
- [ ] T018 Implement `Elm327Protocol` in `lib/features/connection/data/elm327_protocol.dart` with initialize(), sendCommand(), requestPid(), readDtcs(), clearDtcs(), readVin(), querySupportedPids(), dispose()

### PID Decoder

- [ ] T019 Write unit tests for all PID decoding formulas in `test/core/utils/obd2_decoder_test.dart` (RPM: ((A*256)+B)/4, Speed: A, Coolant: A-40, Throttle: (A*100)/255, Load: (A*100)/255, MAF: ((A*256)+B)/100, Intake Temp: A-40, Fuel Status, O2 sensors)
- [ ] T020 Define `PidDefinition` model and PID constant map in `lib/core/constants/obd2_pids.dart` with pid, name, shortName, unit, minValue, maxValue, byteCount, warningThreshold, decode function for all Mode 01 PIDs
- [ ] T021 Implement `OBD2Decoder` in `lib/core/utils/obd2_decoder.dart` with decodePidResponse(pid, rawBytes) → SensorReading, decodeDtcResponse(rawBytes) → List<String>, decodeVinResponse(rawBytes) → String
- [ ] T022 [P] Create `UnitsConverter` in `lib/core/utils/units_converter.dart` (km↔mi, °C↔°F, L↔gal, km/h↔mph)

### OBD2 Manager

- [ ] T023 Write unit tests for OBD2Manager in `test/features/connection/domain/obd2_manager_test.dart` using MockTransport (test connection lifecycle, PID request cycle, reconnection logic)
- [ ] T024 Implement `OBD2Manager` in `lib/features/connection/domain/obd2_manager.dart` — orchestrates Transport + Elm327Protocol + OBD2Decoder, exposes sensorDataStream, connectionStateStream, querySupportedPids(), readDtcs(), clearDtcs(), readVin()

### Database

- [ ] T025 Define Drift tables (vehicles, trips, sensor_logs, dtc_logs, chat_messages, anomaly_alerts) in `lib/shared/database/app_database.dart` per data-model.md with foreign keys, indexes, and validation constraints
- [ ] T026 Run `dart run build_runner build --delete-conflicting-outputs` to generate Drift code and Freezed models

### Data Models (Freezed)

- [ ] T027 [P] Create `SensorReading` freezed model in `lib/features/dashboard/domain/models/sensor_reading.dart` (pid, name, value, unit, min, max, warningThreshold, timestamp)
- [ ] T028 [P] Create `ConnectionState` freezed model in `lib/features/connection/domain/models/connection_state.dart` (status enum, transportType, adapterName, supportedPids, errorMessage)
- [ ] T029 [P] Create `DtcCode` freezed model in `lib/features/diagnostics/domain/models/dtc_code.dart` (code, description, aiAnalysis, severity, detectedAt, clearedAt)
- [ ] T030 [P] Create `Vehicle` freezed model in `lib/features/vehicle/domain/models/vehicle.dart` (id, vin, make, model, year, engine, createdAt)
- [ ] T031 [P] Create `Trip` freezed model in `lib/features/trips/domain/models/trip.dart` (id, vehicleId, startTime, endTime, distanceKm, avgSpeedKmh, maxSpeedKmh, fuelUsedL, driveScore, isComplete)
- [ ] T032 [P] Create `AnomalyResult` freezed model in `lib/features/ai/domain/models/anomaly_result.dart` (score, isAnomaly, triggeringSensors)
- [ ] T033 [P] Create `DiagnosticAnalysis` freezed model in `lib/features/ai/domain/models/diagnostic_analysis.dart` (summary, severity, likelyCause, repairUrgency, recommendations, safetyNote)
- [ ] T034 Run `dart run build_runner build --delete-conflicting-outputs` to generate Freezed code

**Checkpoint**: Foundation ready — Transport abstraction, ELM327 protocol, PID decoder, database, and all data models compile. All unit tests pass. User story implementation can begin.

---

## Phase 3: User Story 1 — Connect to Vehicle via OBD2 Adapter (Priority: P1) 🎯 MVP

**Goal**: User can scan for OBD2 adapters, select one, connect, and see "Connected" status with the adapter initialized.

**Independent Test**: Open app → Tap "Scan" → See adapter list → Tap adapter → See "Connected" with vehicle responding to commands.

### Implementation for User Story 1

- [ ] T035 [US1] Create `connectionProvider` (StreamProvider) in `lib/features/connection/presentation/connection_provider.dart` exposing OBD2Manager.connectionStateStream, with scan(), connect(identifier), disconnect() methods
- [ ] T036 [US1] Implement adapter scanning logic in connection_provider.dart — platform detection to select BT Classic scan (Android) or BLE scan (Android+iOS), return discovered adapter list with name and identifier
- [ ] T037 [US1] Create `ConnectionScreen` in `lib/features/connection/presentation/connection_screen.dart` — scan button, list of discovered adapters, connection status indicator, reconnect button on disconnect, permission request flow
- [ ] T038 [US1] Handle Bluetooth permission requests on Android 12+ (BLUETOOTH_SCAN, BLUETOOTH_CONNECT) and iOS (Bluetooth usage) in connection screen with user-facing explanation dialogs
- [ ] T039 [US1] Implement auto-reconnect on connection drop — show "Connection Lost" banner with "Reconnect" action, attempt single auto-reconnect after 3 seconds

**Checkpoint**: User Story 1 complete — user can scan, connect to an ELM327 adapter, and see "Connected" status. Connection drops are detected and surfaced.

---

## Phase 4: User Story 2 — View Real-Time Vehicle Data (Priority: P1)

**Goal**: Connected user sees a live dashboard with gauges (RPM, speed, coolant temp, throttle, engine load) updating at ≥1 Hz.

**Independent Test**: Connect to adapter → Navigate to Dashboard → See live gauges updating as engine runs → Warning indicator when value exceeds threshold.

### Implementation for User Story 2

- [ ] T040 [US2] Create `LiveDataService` in `lib/features/dashboard/domain/live_data_service.dart` — cycles through supported PIDs requesting each at ~1 Hz, queries supported PIDs on first connect, emits Map<int, SensorReading> via stream
- [ ] T041 [US2] Create `dashboardProvider` (StreamProvider) in `lib/features/dashboard/presentation/dashboard_provider.dart` wrapping LiveDataService.sensorDataStream, depends on connectionProvider being connected
- [ ] T042 [P] [US2] Create `GaugeWidget` in `lib/features/dashboard/presentation/widgets/gauge_widget.dart` — circular gauge with min/max/current value, unit label, warning color when threshold exceeded
- [ ] T043 [P] [US2] Create `SensorTile` in `lib/features/dashboard/presentation/widgets/sensor_tile.dart` — compact card showing sensor name, value, unit, and warning indicator
- [ ] T044 [US2] Create `DashboardScreen` in `lib/features/dashboard/presentation/dashboard_screen.dart` — grid of GaugeWidgets for primary sensors (RPM, speed, coolant), list of SensorTiles for secondary sensors, "Not Supported" for unavailable PIDs, requires active connection to display

**Checkpoint**: User Story 2 complete — live gauges update at ≥1 Hz, warning thresholds highlighted, unsupported PIDs handled gracefully.

---

## Phase 5: User Story 3 — Read and Understand Diagnostic Trouble Codes (Priority: P1)

**Goal**: User can scan for DTCs, see each code with its SAE description, tap for detail, and clear codes with confirmation.

**Independent Test**: Connect → Navigate to Diagnostics → Tap "Scan for Codes" → See DTC list with descriptions → Tap code for detail → Clear codes with confirmation dialog.

### Implementation for User Story 3

- [ ] T045 [US3] Bundle offline DTC database as `assets/data/dtc_database.json` — JSON file mapping DTC code strings to SAE standard descriptions (P0xxx, P1xxx, P2xxx, P3xxx common codes)
- [ ] T046 [US3] Create `DtcRepository` in `lib/features/diagnostics/data/dtc_repository.dart` — loads dtc_database.json on init, provides lookupDescription(code) → String, saves DTC history to Drift database
- [ ] T047 [US3] Create `DtcService` in `lib/features/diagnostics/domain/dtc_service.dart` — calls OBD2Manager.readDtcs(), enriches each code with description from DtcRepository, calls clearDtcs() with logging
- [ ] T048 [US3] Write unit tests for DtcService in `test/features/diagnostics/domain/dtc_service_test.dart` (test DTC parsing, description lookup, clear flow)
- [ ] T049 [US3] Create `diagnosticsProvider` in `lib/features/diagnostics/presentation/diagnostics_provider.dart` — scanDtcs() → List<DtcCode>, clearDtcs() with confirmation state
- [ ] T050 [US3] Create `DiagnosticsScreen` in `lib/features/diagnostics/presentation/diagnostics_screen.dart` — "Scan for Codes" button, DTC list with code + description, tap for detail view, "Clear Codes" button with confirmation dialog, "No trouble codes found" empty state
- [ ] T051 [US3] Create `DtcDetailSheet` bottom sheet in `lib/features/diagnostics/presentation/dtc_detail_sheet.dart` — shows code, full description, freeze frame data (Mode 02), severity indicator

**Checkpoint**: User Story 3 complete — DTC scanning, display, detail view, and clearing all work. Offline descriptions available without internet.

---

## Phase 6: User Story 4 — AI-Powered Diagnostic Analysis (Priority: P2)

**Goal**: User can get AI-generated plain-language analysis of DTCs and chat with the AI about their vehicle.

**Independent Test**: Have DTCs present → Tap "AI Diagnosis" → See analysis with severity and recommendations → Open chat → Ask follow-up → Get contextual response. Offline: see fallback message.

### Implementation for User Story 4

- [ ] T052 [US4] Create abstract `AiProvider` interface in `lib/features/ai/domain/ai_service.dart` per contracts/interfaces.md (analyzeDtcs, chat, isAvailable)
- [ ] T053 [US4] Create `VehicleContext` and `ContextBuilder` in `lib/features/ai/domain/context_builder.dart` — assembles vehicle profile, active DTCs, recent sensor data, trip stats into structured context for AI prompts
- [ ] T054 [US4] Write unit tests for ContextBuilder in `test/features/ai/domain/context_builder_test.dart` (test context assembly with full data, partial data, null vehicle)
- [ ] T055 [US4] Implement `GeminiDataSource` in `lib/features/ai/data/gemini_data_source.dart` using google_generative_ai package — system prompt as automotive diagnostic expert, context injection, structured output parsing for DiagnosticAnalysis
- [ ] T056 [US4] Create `AiRepository` in `lib/features/ai/data/ai_repository.dart` — wraps AiProvider, caches last analysis per DTC in Drift, handles offline fallback
- [ ] T057 [US4] Create `chatProvider` (AsyncNotifier) in `lib/features/ai/presentation/chat_provider.dart` — maintains message list, sends messages with vehicleContext, handles loading/error states, offline detection
- [ ] T058 [US4] Create `ChatScreen` in `lib/features/ai/presentation/chat_screen.dart` — message list with user/AI bubbles, text input, send button, loading indicator during AI response, markdown rendering for AI responses, offline banner with "AI analysis requires internet" message
- [ ] T059 [US4] Add "AI Diagnosis" button to `DiagnosticsScreen` and `DtcDetailSheet` — triggers analysis for selected DTCs, shows inline analysis result, link to open full chat

**Checkpoint**: User Story 4 complete — AI analysis shown for DTCs, chat interface works, offline graceful degradation with cached results.

---

## Phase 7: User Story 5 — Trip Recording and History (Priority: P2)

**Goal**: User can start/stop trip recording, see summary with stats, and browse past trips.

**Independent Test**: Connect → Tap "Start Trip" → Drive/simulate → Tap "Stop Trip" → See summary (distance, duration, avg speed, fuel est) → Open Trip History → See past trips listed.

### Implementation for User Story 5

- [ ] T060 [US5] Create `TripRepository` in `lib/features/trips/data/trip_repository.dart` — CRUD operations on Drift trips table, insert sensor logs, compute aggregates (distance from speed integration, fuel from MAF)
- [ ] T061 [US5] Create `TripRecorder` in `lib/features/trips/domain/trip_recorder.dart` — subscribes to OBD2Manager.sensorDataStream, accumulates distance (speed × dt integration), fuel (MAF-based calculation), tracks max speed, start/stop lifecycle, handles incomplete trips on app restart
- [ ] T062 [US5] Create `tripProvider` (AsyncNotifier) in `lib/features/trips/presentation/trip_provider.dart` — startTrip(), stopTrip(), current trip state (idle/recording/complete), trip history list
- [ ] T063 [US5] Create `TripHistoryScreen` in `lib/features/trips/presentation/trip_history_screen.dart` — list of past trips sorted by date, each showing distance/duration/avg speed/fuel, tap for detail, "Start Trip" / "Stop Trip" FAB when connected
- [ ] T064 [US5] Create trip summary view within TripHistoryScreen — displayed after stopping a trip, shows all computed stats, driving score placeholder (0-100 based on acceleration smoothness)
- [ ] T065 [US5] Handle incomplete trip recovery — on app launch check for trips where is_complete=false and end_time is null, prompt user to save partial data or discard

**Checkpoint**: User Story 5 complete — trip recording captures sensor data, summary computed on stop, history persisted and browsable.

---

## Phase 8: User Story 6 — Vehicle Profile and VIN Decode (Priority: P3)

**Goal**: App reads VIN on first connection, decodes it to year/make/model/engine, stores as vehicle profile, provides context for AI.

**Independent Test**: Connect to vehicle → VIN automatically read → Vehicle Profile shows decoded make/model/year → Manual entry fallback if VIN not available.

### Implementation for User Story 6

- [ ] T066 [US6] Create `VehicleRepository` in `lib/features/vehicle/data/vehicle_repository.dart` — CRUD on Drift vehicles table, lookup by VIN, store/retrieve vehicle profiles
- [ ] T067 [US6] Implement VIN decode logic in `lib/features/vehicle/domain/vin_decoder.dart` — parse 17-char VIN: positions 1-3 (WMI → manufacturer), position 10 (model year), positions 4-8 (vehicle attributes). Include lookup tables for common manufacturers.
- [ ] T068 [US6] Add auto-VIN-read to OBD2Manager connection flow in `lib/features/connection/domain/obd2_manager.dart` — after successful initialize(), call readVin(), decode, check if vehicle exists in DB, create new profile if not
- [ ] T069 [US6] Create `VehicleProfileScreen` in `lib/features/vehicle/presentation/vehicle_profile_screen.dart` — displays VIN, make, model, year, engine, first connected date, manual entry form when VIN unavailable
- [ ] T070 [US6] Wire vehicle context into ContextBuilder — ensure AI chat includes current vehicle's make/model/year/engine in every request

**Checkpoint**: User Story 6 complete — VIN read and decoded on connect, vehicle profile stored and displayed, AI context enriched.

---

## Phase 9: User Story 7 — Real-Time Anomaly Detection (Priority: P3)

**Goal**: On-device TFLite model evaluates live sensor data and alerts user when anomalous patterns detected.

**Independent Test**: Connect with dashboard active → Feed anomalous sensor patterns → See alert notification within 5 seconds → Tap for detail → Normal driving produces no false alerts.

### Implementation for User Story 7

- [ ] T071 [US7] Bundle placeholder TFLite autoencoder model in `assets/models/obd2_anomaly_model.tflite` (small autoencoder trained on normal driving patterns — initial placeholder with reasonable thresholds)
- [ ] T072 [US7] Implement `TfliteDataSource` in `lib/features/ai/data/tflite_data_source.dart` per AnomalyDetector contract — loadModel() from assets, detectAnomaly(normalizedReadings) → AnomalyResult, dispose(), threshold=0.5
- [ ] T073 [US7] Create `AnomalyAlertService` in `lib/features/ai/domain/anomaly_alert_service.dart` — subscribes to sensorDataStream, normalizes readings to 0-1 using PID min/max, feeds to TfliteDataSource, emits AnomalyResult stream, debounce alerts (min 30 seconds between alerts)
- [ ] T074 [US7] Create anomaly alert UI overlay — in-app notification banner on dashboard when anomaly detected, tap to expand detail (triggering sensors, score, recommendation), persists alert to Drift anomaly_alerts table
- [ ] T075 [US7] Add anomaly detection toggle to settings — enable/disable anomaly monitoring, configure sensitivity threshold

**Checkpoint**: User Story 7 complete — anomaly detection runs on live data, alerts display and persist, configurable sensitivity.

---

## Phase 10: Polish & Cross-Cutting Concerns

**Purpose**: Settings, final integration, and quality improvements

- [ ] T076 [P] Create `SettingsScreen` in `lib/features/settings/presentation/settings_screen.dart` — API key configuration (Gemini), unit preferences (metric/imperial), adapter type preference, anomaly detection toggle, WiFi adapter IP configuration, about/version info
- [ ] T077 [P] Create `settingsProvider` in `lib/features/settings/presentation/settings_provider.dart` — read/write settings via flutter_secure_storage (API key) and SharedPreferences (non-sensitive prefs)
- [ ] T078 [P] Create `AppConstants` in `lib/core/constants/app_constants.dart` — app name, version, default settings values, timeout durations, warning thresholds
- [ ] T079 Integrate unit preference (metric/imperial) into dashboard, trip history, and sensor displays via UnitsConverter
- [ ] T080 Add bottom navigation bar to app shell — tabs for Dashboard, Diagnostics, Trips, Settings; connection status indicator in app bar
- [ ] T081 Run `flutter analyze` and fix all lint warnings
- [ ] T082 Run full test suite `flutter test` and verify all tests pass
- [ ] T083 Test on Android device with Bluetooth Classic ELM327 adapter
- [ ] T084 Test on iOS device with BLE OBD2 adapter
- [ ] T085 Run quickstart.md validation — verify all setup steps, permissions, and build succeed on both platforms

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies — start immediately
- **Foundational (Phase 2)**: Depends on Phase 1 — BLOCKS all user stories
- **US1 Connection (Phase 3)**: Depends on Phase 2
- **US2 Dashboard (Phase 4)**: Depends on Phase 2 + Phase 3 (needs active connection)
- **US3 Diagnostics (Phase 5)**: Depends on Phase 2 + Phase 3 (needs active connection)
- **US4 AI Analysis (Phase 6)**: Depends on Phase 5 (needs DTCs to analyze)
- **US5 Trip Recording (Phase 7)**: Depends on Phase 2 + Phase 3 (needs sensor data stream)
- **US6 Vehicle Profile (Phase 8)**: Depends on Phase 2 + Phase 3 (needs VIN read capability)
- **US7 Anomaly Detection (Phase 9)**: Depends on Phase 4 (needs live sensor data stream)
- **Polish (Phase 10)**: Depends on all desired stories being complete

### User Story Dependencies

```text
Phase 1 (Setup)
    │
    ▼
Phase 2 (Foundational)
    │
    ▼
Phase 3 (US1: Connection) ◄── ALL stories depend on this
    │
    ├──► Phase 4 (US2: Dashboard) ──► Phase 9 (US7: Anomaly Detection)
    │
    ├──► Phase 5 (US3: Diagnostics) ──► Phase 6 (US4: AI Analysis)
    │
    ├──► Phase 7 (US5: Trip Recording)
    │
    └──► Phase 8 (US6: Vehicle Profile)
```

### Parallel Opportunities

After Phase 3 (Connection) is complete, these can run in parallel:
- **US2 (Dashboard)** and **US3 (Diagnostics)** and **US5 (Trips)** and **US6 (Vehicle Profile)** — all independent of each other
- US4 (AI) must wait for US3 (Diagnostics)
- US7 (Anomaly) must wait for US2 (Dashboard)

### Within Each Phase

- Models marked [P] → parallel
- Tests before implementation (Protocol & AI layers per constitution)
- Services before screens
- Providers before screens

---

## Parallel Example: Phase 2 (Foundational)

```text
# Parallel batch 1 — Transport implementations + Mock:
T013: BluetoothClassicTransport
T014: BleTransport
T015: WifiTransport
T016: MockTransport

# Parallel batch 2 — Data models (all independent files):
T027: SensorReading model
T028: ConnectionState model
T029: DtcCode model
T030: Vehicle model
T031: Trip model
T032: AnomalyResult model
T033: DiagnosticAnalysis model
```

## Parallel Example: After Phase 3

```text
# These 4 user stories can start simultaneously:
Phase 4 (US2: Dashboard)    — Developer A
Phase 5 (US3: Diagnostics)  — Developer B
Phase 7 (US5: Trips)        — Developer C
Phase 8 (US6: Vehicle)      — Developer D
```

---

## Implementation Strategy

### MVP First (User Stories 1 + 2 + 3)

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational (CRITICAL — blocks all stories)
3. Complete Phase 3: US1 Connection
4. Complete Phase 4: US2 Dashboard
5. Complete Phase 5: US3 Diagnostics
6. **STOP and VALIDATE**: App connects, shows live data, reads DTCs — this is a usable OBD2 app
7. Deploy/demo if ready

### Incremental Delivery

1. Setup + Foundational → Foundation ready
2. US1 (Connection) → Can connect to adapter (MVP foundation)
3. US2 (Dashboard) → Live sensor data visible (MVP core)
4. US3 (Diagnostics) → DTC reading works (MVP complete!)
5. US4 (AI Analysis) → AI-powered diagnostics added
6. US5 (Trips) → Trip recording added
7. US6 (Vehicle Profile) → Vehicle identification added
8. US7 (Anomaly Detection) → Proactive alerting added
9. Polish → Settings, navigation, platform testing

Each increment adds value without breaking previous stories.

---

## Notes

- [P] tasks = different files, no dependencies
- [Story] label maps task to specific user story for traceability
- Constitution Principle IV: Tests required for PID decoder (T019), ELM327 protocol (T017), OBD2Manager (T023), DtcService (T048), ContextBuilder (T054)
- Commit after each task or logical group
- Stop at any checkpoint to validate story independently
- Total: 85 tasks across 10 phases
