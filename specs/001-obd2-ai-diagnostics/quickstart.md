# Quickstart: OBD2 AI Car Diagnostics

**Branch**: `001-obd2-ai-diagnostics` | **Date**: 2026-03-08

## Prerequisites

- **Flutter SDK** 3.x+ with Dart 3.x+
- **Android Studio** (for Android emulator + device testing)
- **Xcode 15+** (for iOS, macOS only)
- **Physical ELM327 OBD2 adapter** (Bluetooth Classic for Android, BLE or WiFi for iOS)
- **OBD2 simulator** (optional, for desk testing without a car)
- **Google Gemini API key** (for AI features — free tier available at ai.google.dev)

## Setup

```bash
# 1. Create the Flutter project in the IronDx directory
flutter create --org com.ironsoftwaredesign --project-name irondx --platforms android,ios .

# 2. Install dependencies
flutter pub add flutter_riverpod go_router
flutter pub add flutter_bluetooth_serial flutter_blue_plus
flutter pub add drift sqlite3_flutter_libs
flutter pub add flutter_secure_storage
flutter pub add google_generative_ai
flutter pub add tflite_flutter
flutter pub add freezed_annotation json_annotation
flutter pub add flutter_markdown
flutter pub add dev:build_runner dev:freezed dev:json_serializable dev:drift_dev

# 3. Run code generation (after writing model classes)
dart run build_runner build --delete-conflicting-outputs

# 4. Verify setup
flutter analyze
flutter test
```

## Android Configuration

### Permissions (android/app/src/main/AndroidManifest.xml)

```xml
<uses-permission android:name="android.permission.BLUETOOTH" />
<uses-permission android:name="android.permission.BLUETOOTH_ADMIN" />
<uses-permission android:name="android.permission.BLUETOOTH_SCAN" />
<uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.INTERNET" />
```

### Min SDK (android/app/build.gradle)

```groovy
minSdkVersion 26  // Android 8.0
```

## iOS Configuration

### Permissions (ios/Runner/Info.plist)

```xml
<key>NSBluetoothAlwaysUsageDescription</key>
<string>IronDx needs Bluetooth to connect to your OBD2 adapter</string>
<key>NSBluetoothPeripheralUsageDescription</key>
<string>IronDx needs Bluetooth to communicate with your vehicle</string>
<key>NSLocationWhenInUseUsageDescription</key>
<string>Location is required to scan for Bluetooth devices</string>
```

### Min Deployment Target

```text
iOS 14.0
```

## Running

```bash
# Android (with device connected)
flutter run -d android

# iOS (with device connected, macOS only)
flutter run -d ios

# Run tests
flutter test

# Run code generation in watch mode
dart run build_runner watch --delete-conflicting-outputs
```

## Testing Without a Car

1. **OBD2 Simulator**: Purchase an ELM327 OBD2 simulator (~$25-50) that emulates a vehicle ECU
2. **Mock Transport**: Use the `MockTransport` class in tests to inject predefined responses
3. **Recorded Data**: Replay saved sensor data sessions for dashboard and anomaly detection testing

## Key Development Flows

### First milestone: Read RPM end-to-end
1. Implement `Transport` interface + `BluetoothClassicTransport`
2. Implement `Elm327Protocol` with `initialize()` and `requestPid()`
3. Implement PID decoder for RPM (0x0C)
4. Create connection screen → connect → send `01 0C` → display RPM value

### Second milestone: Full dashboard
1. Add all Mode 01 PID decoders
2. Query supported PIDs on connect
3. Build gauge widgets
4. Stream live data at 1 Hz

### Third milestone: DTC reading + AI
1. Implement `readDtcs()` and `clearDtcs()`
2. Bundle DTC database JSON
3. Integrate Gemini API for analysis
4. Build chat UI
