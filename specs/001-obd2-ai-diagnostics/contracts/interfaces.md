# Interface Contracts: OBD2 Transport Layer

**Branch**: `001-obd2-ai-diagnostics` | **Date**: 2026-03-08

## Transport Interface

The core abstraction that all OBD2 communication goes through. Platform-specific implementations (Bluetooth Classic, BLE, WiFi) implement this interface.

### Contract: Transport

```text
Interface: Transport

Methods:
  connect(identifier: String) → Future<void>
    - Establishes connection to the OBD2 adapter
    - identifier: device address (BT), device UUID (BLE), or IP:port (WiFi)
    - Throws: TransportException on failure (timeout, device not found, permission denied)

  disconnect() → Future<void>
    - Cleanly closes the transport connection
    - Idempotent: calling on already-disconnected transport is a no-op

  write(data: List<int>) → Future<void>
    - Sends raw bytes to the adapter
    - data: ASCII-encoded ELM327 command bytes
    - Throws: TransportException if not connected

  dataStream → Stream<List<int>>
    - Continuous stream of raw bytes received from the adapter
    - Emits chunks as they arrive (not line-buffered)
    - Stream closes when connection is lost or disconnect() is called

  connectionState → Stream<TransportConnectionState>
    - Emits state changes: disconnected, connecting, connected, error

  isConnected → bool
    - Current connection status (synchronous check)

Properties:
  type → TransportType
    - Returns: bluetoothClassic, ble, or wifi
```

### Contract: TransportConnectionState

```text
Enum: TransportConnectionState
  Values: disconnected, connecting, connected, error
```

### Contract: TransportType

```text
Enum: TransportType
  Values: bluetoothClassic, ble, wifi
```

### Contract: TransportException

```text
Exception: TransportException
  Fields:
    message: String     - Human-readable error description
    type: ErrorType     - deviceNotFound, connectionFailed, permissionDenied, timeout, sendFailed
    cause: Object?      - Underlying platform exception (optional)
```

---

## ELM327 Protocol Interface

Builds on Transport to provide OBD2-level operations.

### Contract: Elm327Protocol

```text
Interface: Elm327Protocol

Constructor:
  Elm327Protocol(transport: Transport)

Methods:
  initialize() → Future<void>
    - Sends AT initialization sequence: ATZ, ATE0, ATL0, ATSP0, ATH0
    - Waits for each response before sending next command
    - Throws: Elm327Exception if adapter does not respond correctly

  sendCommand(command: String) → Future<String>
    - Sends a raw ELM327 command and returns the response
    - Appends \r terminator if not present
    - Waits for > prompt indicating response complete
    - Timeout: 2 seconds per command
    - Throws: Elm327Exception on timeout, "NO DATA", "UNABLE TO CONNECT", "?" responses

  requestPid(mode: int, pid: int) → Future<List<int>>
    - Sends OBD2 PID request (e.g., mode=0x01, pid=0x0C)
    - Returns: raw data bytes (excluding mode+pid echo)
    - Throws: PidNotSupportedException if "NO DATA" received

  readDtcs() → Future<List<String>>
    - Sends Mode 03 request
    - Parses response into list of DTC strings (e.g., ["P0301", "P0420"])
    - Returns empty list if no DTCs

  clearDtcs() → Future<void>
    - Sends Mode 04 request to clear all DTCs
    - Throws: Elm327Exception on failure

  readVin() → Future<String?>
    - Sends Mode 09 PID 02 request
    - Parses multi-line response into 17-character VIN string
    - Returns null if VIN not supported

  querySupportedPids() → Future<Set<int>>
    - Sends PID 0x00, 0x20, 0x40, 0x60 requests
    - Decodes bitmask responses to determine which PIDs are supported
    - Returns: set of supported PID numbers

  dispose() → void
    - Cleans up any internal subscriptions
```

---

## AI Provider Interface

Abstraction for cloud AI services. Allows swapping providers without changing app logic.

### Contract: AiProvider

```text
Interface: AiProvider

Methods:
  analyzeDtcs(
    dtcCodes: List<String>,
    sensorData: Map<String, double>,
    vehicleInfo: VehicleContext
  ) → Future<DiagnosticAnalysis>
    - Sends DTC codes with sensor context for analysis
    - Returns structured analysis with severity, cause, and recommendations
    - Throws: AiProviderException on network error or API failure

  chat(
    message: String,
    conversationHistory: List<ChatMessage>,
    vehicleContext: VehicleContext
  ) → Future<String>
    - Sends a chat message with full conversation history and vehicle context
    - Returns: AI response text
    - Throws: AiProviderException on failure

  isAvailable() → Future<bool>
    - Checks if the AI service is reachable (network + valid API key)
    - Returns false if offline or misconfigured
```

### Contract: DiagnosticAnalysis

```text
Data class: DiagnosticAnalysis
  Fields:
    summary: String           - Plain-language summary of the diagnosis
    severity: String          - "low", "medium", "high", "critical"
    likelyCause: String       - Most probable root cause
    repairUrgency: String     - "immediate", "soon", "monitor", "informational"
    recommendations: List<String>  - Ordered list of suggested actions
    safetyNote: String?       - Warning if vehicle shouldn't be driven
```

### Contract: VehicleContext

```text
Data class: VehicleContext
  Fields:
    make: String?
    model: String?
    year: int?
    engine: String?
    activeDtcs: List<String>
    recentSensorData: Map<String, double>
    recentTripStats: TripSummary?
```

---

## Anomaly Detector Interface

Abstraction for on-device ML inference.

### Contract: AnomalyDetector

```text
Interface: AnomalyDetector

Methods:
  loadModel() → Future<void>
    - Loads TFLite model from bundled assets
    - Must be called once before detectAnomaly()
    - Throws: ModelLoadException if asset not found or model invalid

  detectAnomaly(readings: List<double>) → AnomalyResult
    - Synchronous inference on normalized sensor values
    - Input: [rpm_norm, speed_norm, coolant_norm, throttle_norm, load_norm, maf_norm]
    - Values normalized to 0.0–1.0 range using PID min/max
    - Returns: score and whether it exceeds threshold

  dispose() → void
    - Releases model resources

Properties:
  isLoaded → bool
    - Whether model has been successfully loaded
  threshold → double
    - Anomaly score threshold (default: 0.5, configurable)
```

### Contract: AnomalyResult

```text
Data class: AnomalyResult
  Fields:
    score: double             - Anomaly confidence (0.0 = normal, 1.0 = highly anomalous)
    isAnomaly: bool           - Whether score exceeds threshold
    triggeringSensors: List<String>  - Sensor names with highest reconstruction error
```
