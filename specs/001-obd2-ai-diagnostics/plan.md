# Implementation Plan: OBD2 AI Car Diagnostics

**Branch**: `001-obd2-ai-diagnostics` | **Date**: 2026-03-08 | **Spec**: [spec.md](spec.md)
**Input**: Feature specification from `/specs/001-obd2-ai-diagnostics/spec.md`

## Summary

Build a Flutter mobile app (Android + iOS) that connects to vehicle OBD2 ports via ELM327-compatible Bluetooth/BLE/WiFi adapters, displays real-time sensor data, reads and clears diagnostic trouble codes, provides AI-powered diagnostic analysis via Google Gemini, records trips with driving statistics, and runs on-device anomaly detection using TensorFlow Lite. The app follows a feature-based architecture with Riverpod state management, Drift local database, and a transport abstraction layer to handle platform-specific Bluetooth differences.

## Technical Context

**Language/Version**: Dart 3.x / Flutter 3.x  
**Primary Dependencies**: flutter_riverpod, go_router, flutter_bluetooth_serial (Android BT Classic), flutter_blue_plus (BLE), drift (SQLite), google_generative_ai (Gemini), tflite_flutter, flutter_secure_storage, freezed  
**Storage**: SQLite via Drift (local on-device), flutter_secure_storage (API keys)  
**Testing**: flutter_test, mockito, integration_test  
**Target Platform**: Android 8.0+ (API 26), iOS 14+  
**Project Type**: mobile-app  
**Performance Goals**: Dashboard sensor updates ≥1 Hz, DTC scan <5s, AI response <15s, 60 fps UI  
**Constraints**: Offline-capable for core features, <100MB app size, secure credential storage, minimal battery drain during monitoring  
**Scale/Scope**: ~10 screens, 7 feature modules, 26 functional requirements, single-user local-first app

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Status | Evidence |
|-----------|--------|----------|
| I. Feature-Based Architecture | PASS | Each of 7 features (connection, dashboard, diagnostics, ai, trips, vehicle, settings) is a self-contained module with data/domain/presentation layers |
| II. Stream-Driven Data Flow | PASS | OBD2 data modeled as Dart Streams from transport → protocol → decoder → UI/storage. Riverpod StreamProviders expose data reactively |
| III. Platform Abstraction (NON-NEGOTIABLE) | PASS | Abstract `Transport` interface with BT Classic, BLE, and WiFi implementations. Domain/presentation never reference platform APIs |
| IV. Test-First for Protocol & AI | PASS | Unit tests for every PID decoder formula, integration tests for ELM327 sequences, mock transports for adapter-free testing planned |
| V. Security & Privacy by Default | PASS | API keys in flutter_secure_storage, vehicle data on-device, HTTPS-only cloud calls, minimal permission requests |
| VI. Offline-First Design | PASS | Bundled DTC database, TFLite model in assets, core features work without internet, graceful degradation for AI |
| VII. Simplicity & YAGNI | PASS | Standard Flutter/Dart patterns, no custom frameworks, feature set matches spec requirements exactly |

**Gate result: ALL PASS** — proceed to Phase 0.

## Project Structure

### Documentation (this feature)

```text
specs/001-obd2-ai-diagnostics/
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/           # Phase 1 output
└── tasks.md             # Phase 2 output (/speckit.tasks command)
```

### Source Code (repository root)

```text
lib/
├── main.dart
├── app.dart
│
├── core/
│   ├── constants/
│   │   ├── obd2_pids.dart
│   │   └── app_constants.dart
│   ├── errors/
│   │   └── failures.dart
│   └── utils/
│       ├── obd2_decoder.dart
│       └── units_converter.dart
│
├── features/
│   ├── connection/
│   │   ├── data/
│   │   │   ├── transports/
│   │   │   │   ├── bluetooth_classic_transport.dart
│   │   │   │   ├── ble_transport.dart
│   │   │   │   └── wifi_transport.dart
│   │   │   └── elm327_protocol.dart
│   │   ├── domain/
│   │   │   ├── transport.dart
│   │   │   └── obd2_manager.dart
│   │   └── presentation/
│   │       ├── connection_screen.dart
│   │       └── connection_provider.dart
│   │
│   ├── dashboard/
│   │   ├── domain/
│   │   │   └── live_data_service.dart
│   │   └── presentation/
│   │       ├── dashboard_screen.dart
│   │       ├── widgets/
│   │       │   ├── gauge_widget.dart
│   │       │   └── sensor_tile.dart
│   │       └── dashboard_provider.dart
│   │
│   ├── diagnostics/
│   │   ├── data/
│   │   │   └── dtc_repository.dart
│   │   ├── domain/
│   │   │   ├── dtc_service.dart
│   │   │   └── models/
│   │   │       └── dtc_code.dart
│   │   └── presentation/
│   │       ├── diagnostics_screen.dart
│   │       └── diagnostics_provider.dart
│   │
│   ├── ai/
│   │   ├── data/
│   │   │   ├── gemini_data_source.dart
│   │   │   ├── tflite_data_source.dart
│   │   │   └── ai_repository.dart
│   │   ├── domain/
│   │   │   ├── ai_service.dart
│   │   │   ├── context_builder.dart
│   │   │   └── models/
│   │   │       ├── anomaly_result.dart
│   │   │       └── health_report.dart
│   │   └── presentation/
│   │       ├── chat_screen.dart
│   │       └── chat_provider.dart
│   │
│   ├── trips/
│   │   ├── data/
│   │   │   └── trip_repository.dart
│   │   ├── domain/
│   │   │   ├── trip_recorder.dart
│   │   │   └── models/
│   │   │       └── trip.dart
│   │   └── presentation/
│   │       ├── trip_history_screen.dart
│   │       └── trip_provider.dart
│   │
│   ├── vehicle/
│   │   ├── data/
│   │   │   └── vehicle_repository.dart
│   │   ├── domain/
│   │   │   └── models/
│   │   │       └── vehicle.dart
│   │   └── presentation/
│   │       └── vehicle_profile_screen.dart
│   │
│   └── settings/
│       └── presentation/
│           ├── settings_screen.dart
│           └── settings_provider.dart
│
├── shared/
│   ├── database/
│   │   └── app_database.dart
│   ├── widgets/
│   ├── theme/
│   │   └── app_theme.dart
│   └── routing/
│       └── app_router.dart
│
├── assets/
│   ├── models/
│   │   └── obd2_anomaly_model.tflite
│   └── data/
│       └── dtc_database.json
│
test/
├── core/
│   └── utils/
│       └── obd2_decoder_test.dart
├── features/
│   ├── connection/
│   │   ├── data/
│   │   │   └── elm327_protocol_test.dart
│   │   └── domain/
│   │       └── obd2_manager_test.dart
│   ├── diagnostics/
│   │   └── domain/
│   │       └── dtc_service_test.dart
│   └── ai/
│       └── domain/
│           └── context_builder_test.dart
└── integration_test/
    └── connection_test.dart
```

**Structure Decision**: Single Flutter project with feature-based module organization. No separate backend — the app is local-first with direct cloud AI API calls. Platform-specific code is isolated to transport implementations. The `shared/` directory contains cross-cutting concerns (database, theme, routing).

## Complexity Tracking

No constitution violations. Table intentionally empty.
