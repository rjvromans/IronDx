# Data Model: OBD2 AI Car Diagnostics

**Branch**: `001-obd2-ai-diagnostics` | **Date**: 2026-03-08

## Entity Relationship Diagram

```text
┌──────────────┐       ┌──────────────┐       ┌──────────────────┐
│   Vehicle    │──1:N──│    Trip      │──1:N──│  SensorLog       │
│              │       │              │       │                  │
│ id (PK)      │       │ id (PK)      │       │ id (PK)          │
│ vin          │       │ vehicle_id   │       │ trip_id (FK)     │
│ make         │       │ start_time   │       │ pid              │
│ model        │       │ end_time     │       │ value            │
│ year         │       │ distance_km  │       │ raw_hex          │
│ engine       │       │ avg_speed    │       │ timestamp        │
│ created_at   │       │ max_speed    │       └──────────────────┘
└──────┬───────┘       │ fuel_used_l  │
       │               │ drive_score  │
       │               │ is_complete  │
       │               └──────────────┘
       │
       ├──1:N──┌──────────────────┐
       │       │    DtcLog        │
       │       │                  │
       │       │ id (PK)          │
       │       │ vehicle_id (FK)  │
       │       │ code             │
       │       │ description      │
       │       │ ai_analysis      │
       │       │ severity         │
       │       │ detected_at      │
       │       │ cleared_at       │
       │       └──────────────────┘
       │
       ├──1:N──┌──────────────────┐
       │       │  ChatMessage     │
       │       │                  │
       │       │ id (PK)          │
       │       │ vehicle_id (FK)  │
       │       │ role             │
       │       │ content          │
       │       │ context_snapshot │
       │       │ created_at       │
       │       └──────────────────┘
       │
       └──1:N──┌──────────────────┐
               │  AnomalyAlert   │
               │                  │
               │ id (PK)          │
               │ vehicle_id (FK)  │
               │ trip_id (FK,null)│
               │ sensors          │
               │ anomaly_score    │
               │ description      │
               │ recommendation   │
               │ created_at       │
               │ is_read          │
               └──────────────────┘
```

## Entities

### Vehicle

Represents a physical car identified by VIN.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | Integer | PK, auto-increment | Internal identifier |
| vin | Text | Unique, nullable | Vehicle Identification Number (null if VIN read fails) |
| make | Text | Not null | Manufacturer (e.g., "Toyota") |
| model | Text | Not null | Model name (e.g., "Camry") |
| year | Integer | Not null | Model year |
| engine | Text | Nullable | Engine description (e.g., "2.5L 4-cyl") |
| created_at | DateTime | Not null, default now | First connection timestamp |

**Validation rules**:
- VIN must be exactly 17 characters when present (SAE J1979 standard)
- Year must be between 1996 and current year + 1
- Make and model are populated from VIN decode or manual entry

### Trip

A recorded driving session belonging to a vehicle.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | Integer | PK, auto-increment | Internal identifier |
| vehicle_id | Integer | FK → Vehicle.id, not null | Associated vehicle |
| start_time | DateTime | Not null | Trip start timestamp |
| end_time | DateTime | Nullable | Trip end (null while recording) |
| distance_km | Real | Not null, default 0 | Total distance traveled |
| avg_speed_kmh | Real | Nullable | Average speed |
| max_speed_kmh | Real | Nullable | Peak speed |
| fuel_used_l | Real | Nullable | Estimated fuel consumption |
| drive_score | Integer | Nullable, range 0-100 | Driving efficiency score |
| is_complete | Boolean | Not null, default false | Whether trip was properly ended |

**State transitions**:
- `recording` (end_time null, is_complete false) → `completed` (end_time set, is_complete true)
- `recording` → `incomplete` (end_time null, is_complete false) — on force-close; user prompted on next launch

**Validation rules**:
- end_time must be after start_time when set
- distance_km must be >= 0
- drive_score range 0–100 when present

### SensorLog

A single data point from a vehicle PID during a trip.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | Integer | PK, auto-increment | Internal identifier |
| trip_id | Integer | FK → Trip.id, not null | Associated trip |
| pid | Integer | Not null | OBD2 PID number (e.g., 0x0C for RPM) |
| value | Real | Not null | Decoded physical value |
| raw_hex | Text | Nullable | Raw hex response for debugging |
| timestamp | DateTime | Not null | Reading timestamp |

**Indexes**:
- Composite index on (trip_id, timestamp) for efficient time-range queries
- Index on (trip_id, pid) for per-PID aggregation

**Validation rules**:
- PID must be a valid Mode 01 PID (0x00–0xFF)
- Timestamp must fall within the trip's start_time–end_time window

### DtcLog

A diagnostic trouble code occurrence for a vehicle.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | Integer | PK, auto-increment | Internal identifier |
| vehicle_id | Integer | FK → Vehicle.id, not null | Associated vehicle |
| code | Text | Not null | DTC string (e.g., "P0301") |
| description | Text | Not null | SAE standard description |
| ai_analysis | Text | Nullable | AI-generated explanation (cached) |
| severity | Text | Nullable | "low", "medium", "high", "critical" |
| detected_at | DateTime | Not null | When the code was first read |
| cleared_at | DateTime | Nullable | When the code was cleared (null if still active) |

**Validation rules**:
- Code must match pattern: `[PCBU][0-3][0-9A-F]{3}` (SAE standard DTC format)
- Severity must be one of: "low", "medium", "high", "critical" when set

### ChatMessage

A message in an AI conversation about a vehicle.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | Integer | PK, auto-increment | Internal identifier |
| vehicle_id | Integer | FK → Vehicle.id, not null | Associated vehicle |
| role | Text | Not null | "user", "assistant", or "system" |
| content | Text | Not null | Message text |
| context_snapshot | Text | Nullable | JSON snapshot of vehicle state at time of message |
| created_at | DateTime | Not null, default now | Message timestamp |

**Validation rules**:
- Role must be one of: "user", "assistant", "system"
- Content must not be empty

### AnomalyAlert

An anomaly detected by the on-device AI model.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | Integer | PK, auto-increment | Internal identifier |
| vehicle_id | Integer | FK → Vehicle.id, not null | Associated vehicle |
| trip_id | Integer | FK → Trip.id, nullable | Trip during which anomaly occurred (null if not recording) |
| sensors | Text | Not null | JSON array of sensor PIDs that triggered the anomaly |
| anomaly_score | Real | Not null | Model confidence score (0.0–1.0) |
| description | Text | Not null | Human-readable anomaly description |
| recommendation | Text | Nullable | Suggested action |
| created_at | DateTime | Not null, default now | Detection timestamp |
| is_read | Boolean | Not null, default false | Whether user has seen this alert |

**Validation rules**:
- anomaly_score must be between 0.0 and 1.0
- sensors must be valid JSON array

## In-Memory Models (Not Persisted)

### SensorReading

Real-time sensor value displayed on dashboard. Exists only in memory during active connection.

| Field | Type | Description |
|-------|------|-------------|
| pid | int | OBD2 PID number |
| name | String | Human-readable name (e.g., "RPM") |
| value | double | Decoded value |
| unit | String | Unit string (e.g., "rpm", "km/h", "°C") |
| min | double | Minimum possible value |
| max | double | Maximum possible value |
| warningThreshold | double? | Value above which a warning is shown |
| timestamp | DateTime | Reading timestamp |

### ConnectionState

Current OBD2 adapter connection status.

| Field | Type | Description |
|-------|------|-------------|
| status | enum | disconnected, scanning, connecting, initializing, connected, error |
| transportType | enum | bluetoothClassic, ble, wifi |
| adapterName | String? | Name or identifier of connected adapter |
| supportedPids | Set\<int\> | PIDs the connected vehicle supports |
| errorMessage | String? | Error description when status is error |

### PidDefinition

Static definition for a supported OBD2 PID. Loaded from constants at app startup.

| Field | Type | Description |
|-------|------|-------------|
| pid | int | PID number (e.g., 0x0C) |
| name | String | Display name (e.g., "Engine RPM") |
| shortName | String | Abbreviated name (e.g., "RPM") |
| unit | String | Unit of measurement |
| minValue | double | Formula minimum |
| maxValue | double | Formula maximum |
| byteCount | int | Number of data bytes in response (1 or 2) |
| warningThreshold | double? | Optional warning level |
| decode | Function | `(int a, [int? b]) → double` |
