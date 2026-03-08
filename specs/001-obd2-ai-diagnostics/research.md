# Research: OBD2 AI Car Diagnostics

**Branch**: `001-obd2-ai-diagnostics` | **Date**: 2026-03-08

## R1: ELM327 Bluetooth Communication in Flutter

**Decision**: Use `flutter_bluetooth_serial` for Android Bluetooth Classic SPP, `flutter_blue_plus` for BLE on both platforms, and raw `dart:io` Sockets for WiFi OBD2 adapters.

**Rationale**:
- Most consumer ELM327 adapters use Bluetooth Classic SPP (Serial Port Profile). `flutter_bluetooth_serial` is the most mature Flutter package for SPP on Android.
- Apple forbids third-party Bluetooth Classic (MFi program required). iOS users must use BLE-based adapters (OBDLink MX+, Vgate iCar Pro BLE) or WiFi adapters. `flutter_blue_plus` handles BLE on both Android and iOS.
- WiFi OBD2 adapters create a local WiFi hotspot. The app connects via TCP socket to a fixed IP (typically 192.168.0.10:35000). No special package needed — `dart:io` Socket works directly.
- The abstract `Transport` interface unifies all three behind a common `Stream<List<int>>` read / `write(List<int>)` API.

**Alternatives considered**:
- `flutter_reactive_ble`: Good BLE package but less mature for OBD2 use cases. `flutter_blue_plus` has broader community adoption and better documentation.
- `obd2_plugin` (community): Wraps native OBD2 libraries but locks you into a specific protocol implementation. Building our own gives full control over command timing and error handling.
- Single unified Bluetooth package: No package handles both Classic and BLE well on both platforms. Two packages with a shared interface is the pragmatic choice.

## R2: ELM327 Protocol Implementation

**Decision**: Implement ELM327 AT command protocol in Dart, handling initialization, PID requests, DTC reading, and response parsing.

**Rationale**:
- ELM327 uses a simple text-based AT command protocol over serial. Commands are ASCII strings terminated by `\r`. Responses are ASCII hex terminated by `>` prompt.
- Initialization sequence: `ATZ` (reset) → `ATE0` (echo off) → `ATL0` (linefeeds off) → `ATSP0` (auto protocol select) → `ATH0` (headers off).
- PID requests: Send mode + PID as hex (e.g., `01 0C\r` for RPM). Response is hex bytes (e.g., `41 0C 1A F8`).
- DTC requests: `03\r` returns DTCs as 2-byte pairs. First nibble encodes category (P/C/B/U), remaining 3 nibbles are the code number.
- Parsing is deterministic and well-documented in the ELM327 datasheet. No ambiguity — straightforward to implement and test.

**Alternatives considered**:
- Using a native OBD2 library via platform channels: Adds complexity and defeats the cross-platform benefit. The protocol is simple enough to implement in pure Dart.

## R3: PID Decoding Formulas

**Decision**: Implement SAE J1979 standard PID decoding formulas in a lookup-based decoder.

**Rationale**:
- Each PID has a documented formula. Examples:
  - RPM (0x0C): `((A * 256) + B) / 4` → range 0–16,383.75 rpm
  - Speed (0x0D): `A` → range 0–255 km/h
  - Coolant Temp (0x05): `A - 40` → range -40–215°C
  - Throttle (0x11): `(A * 100) / 255` → range 0–100%
  - Engine Load (0x04): `(A * 100) / 255` → range 0–100%
  - MAF (0x10): `((A * 256) + B) / 100` → range 0–655.35 g/s
- A `Map<int, PidDefinition>` provides O(1) lookup. Each `PidDefinition` contains: name, unit, min/max, byte count, and decode function.
- All formulas are from public SAE standard. No licensing issues.

**Alternatives considered**:
- Dynamic formula evaluation from JSON config: Over-engineered for a fixed standard. The PID table changes infrequently. Dart functions are simpler and type-safe.

## R4: State Management with Riverpod for Streaming Data

**Decision**: Use Riverpod with `StreamProvider` for real-time OBD2 data and `AsyncNotifierProvider` for stateful features (trips, AI chat).

**Rationale**:
- OBD2 data is inherently streaming — continuous reads at ~1 Hz per PID. Riverpod's `StreamProvider` maps directly to this pattern.
- `obd2ConnectionProvider` (StreamProvider): Emits connection state changes.
- `liveSensorDataProvider` (StreamProvider): Emits `Map<int, SensorReading>` updated per PID cycle.
- `dtcCodesProvider` (FutureProvider): One-shot read triggered by user.
- `tripRecorderProvider` (AsyncNotifier): Manages start/stop/recording state.
- `aiChatProvider` (AsyncNotifier): Manages message list and API calls.
- Provider scoping: Connection provider is app-wide. Dashboard providers are scoped to dashboard screen lifecycle. Trip provider persists across navigation.

**Alternatives considered**:
- BLoC: More boilerplate for streams that Riverpod handles natively. BLoC's event/state separation adds overhead without benefit for this data-flow pattern.
- GetX: Less testable, relies on singletons, poor separation of concerns.
- Raw InheritedWidget + StreamBuilder: Verbose, no caching, no dependency injection.

## R5: Local Database Design with Drift

**Decision**: Use Drift (SQLite ORM for Dart) with 6 tables: vehicles, trips, sensor_logs, dtc_logs, chat_messages, anomaly_alerts.

**Rationale**:
- Drift generates type-safe Dart code from table definitions. Reactive queries via `watch()` methods integrate directly with Riverpod.
- SQLite is bundled on both Android and iOS — zero server dependency.
- Schema supports the entity model from the spec with proper foreign keys (trip → vehicle, sensor_log → trip, dtc_log → vehicle, chat_message → vehicle).
- Sensor log table will accumulate data. Indexing on (trip_id, timestamp) is critical. Drift supports migrations for schema evolution.
- Estimated storage: ~1 KB per sensor reading at 1 Hz × 6 PIDs = ~6 KB/s = ~21 MB/hour of driving. Acceptable for modern devices. Will add configurable retention policy (default: 90 days).

**Alternatives considered**:
- Hive/Isar: NoSQL boxes. Good for simple key-value but weaker for relational queries (join trips with sensor data, filter DTCs by vehicle). OBD2 data is inherently relational.
- sqflite: Lower-level, no code generation, manual SQL strings. Drift provides the same SQLite engine with type safety.
- Floor: Another SQLite ORM but less actively maintained than Drift.

## R6: Google Gemini API Integration

**Decision**: Use `google_generative_ai` (Dart package) with Gemini as the primary AI provider, behind an abstract `AiProvider` interface.

**Rationale**:
- Google provides a first-party Dart SDK (`google_generative_ai`). No third-party wrapper needed.
- Gemini has a free tier sufficient for development and low-volume usage.
- The AI context builder assembles: vehicle profile (VIN decode), active DTCs, last N sensor readings, recent trip stats, and user question into a structured prompt.
- System prompt establishes the AI as an automotive diagnostic expert. Per-request context injection ensures relevant, vehicle-specific answers.
- Abstract `AiProvider` interface allows swapping to OpenAI, Anthropic, or local LLM in the future without changing domain/presentation code.

**Alternatives considered**:
- OpenAI GPT-4o: Excellent quality but no first-party Dart SDK. Would need HTTP client wrapper. Also more expensive for end users.
- Anthropic Claude: Same situation — no Dart SDK, HTTP-only.
- Local LLM on device: Not feasible for diagnostic-quality responses on mobile hardware in 2026. TFLite is reserved for lightweight anomaly detection only.

## R7: On-Device Anomaly Detection with TFLite

**Decision**: Bundle a pre-trained TFLite autoencoder model for sensor anomaly detection. Inference runs on-device via `tflite_flutter`.

**Rationale**:
- An autoencoder learns "normal" sensor patterns. High reconstruction error = anomaly. This is unsupervised — no labeled fault data needed.
- Input: vector of normalized sensor values [RPM, speed, coolant_temp, throttle, engine_load, MAF]. Output: reconstruction + error score.
- Threshold-based alerting: if error > calibrated threshold → trigger alert.
- `tflite_flutter` runs the model on CPU/GPU delegate. Inference for a single reading is <5ms — negligible impact on UI thread.
- Model file size: ~50-200 KB for a small autoencoder. Bundled in assets.
- Initial model will be trained on publicly available driving datasets. Accuracy improves as more user data is collected (future feature: personalized model).

**Alternatives considered**:
- Rule-based anomaly detection (if RPM > X and speed < Y): Too rigid, misses complex patterns, high false positive rate.
- Cloud-based anomaly detection: Adds latency and internet dependency. Defeats offline-first principle.
- PyTorch Mobile: Larger runtime, less Flutter integration than TFLite.

## R8: iOS Bluetooth Constraints

**Decision**: BLE-only for iOS with WiFi as fallback. Guide users to compatible adapters in onboarding.

**Rationale**:
- Apple's MFi (Made for iPhone) program restricts Bluetooth Classic SPP to licensed accessories. Most $15 ELM327 adapters are not MFi-certified.
- BLE-based OBD2 adapters (OBDLink MX+, Vgate iCar Pro BLE, Veepeak BLE) work on iOS without MFi. They use GATT services instead of SPP.
- WiFi OBD2 adapters work by creating a local hotspot. The phone connects to the hotspot WiFi, then the app connects via TCP socket. This works on iOS but disconnects from cellular data.
- The app will show an adapter compatibility guide during onboarding for iOS users, recommending BLE adapters.
- `flutter_blue_plus` handles both Android BLE and iOS BLE identically — no platform-specific code in the BLE transport.

**Alternatives considered**:
- Only supporting WiFi on iOS: Limits adapter choices and disconnects cellular. BLE is the better experience.
- Applying for MFi: Requires Apple approval, hardware licensing fees, and physical certified hardware. Not viable for an indie app.
