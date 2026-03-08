# Feature Specification: OBD2 AI Car Diagnostics

**Feature Branch**: `001-obd2-ai-diagnostics`  
**Created**: 2026-03-08  
**Status**: Draft  
**Input**: User description: "Flutter OBD2 AI car diagnostics app with Bluetooth connectivity, real-time sensor monitoring, AI-powered diagnostics, and trip recording for Android and iOS"

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Connect to Vehicle via OBD2 Adapter (Priority: P1)

A car owner opens the IronDx app, scans for nearby OBD2 adapters (Bluetooth Classic on Android, BLE or WiFi on iOS), selects their adapter from the list, and establishes a connection. The app initializes the ELM327 adapter and confirms the vehicle link is active. The user sees a "Connected" status with their vehicle identifier.

**Why this priority**: Without a working OBD2 connection, no other feature in the app can function. This is the foundational capability that everything else builds on.

**Independent Test**: Can be fully tested by pairing with a physical ELM327 adapter (or OBD2 simulator) and verifying successful connection handshake, delivering the ability to communicate with a vehicle's ECU.

**Acceptance Scenarios**:

1. **Given** the app is open and Bluetooth is enabled, **When** the user taps "Scan for Adapters", **Then** a list of discoverable OBD2 adapters appears within 10 seconds
2. **Given** a list of adapters is displayed, **When** the user taps an adapter, **Then** the app connects, initializes the ELM327 protocol, and displays "Connected" status
3. **Given** the adapter is connected, **When** the connection drops unexpectedly, **Then** the app displays a "Connection Lost" message and offers a "Reconnect" option
4. **Given** the user is on iOS, **When** they scan for adapters, **Then** only BLE and WiFi adapters are shown (not Bluetooth Classic)

---

### User Story 2 - View Real-Time Vehicle Data (Priority: P1)

Once connected, the user navigates to a live dashboard showing real-time gauges and values from their vehicle: RPM, speed, coolant temperature, throttle position, engine load, and fuel system status. Values update continuously as the vehicle runs.

**Why this priority**: Real-time data display is the core value proposition of an OBD2 app. Users expect to see what their car is doing right now. This also validates the entire data pipeline from adapter to screen.

**Independent Test**: Can be tested by connecting to a vehicle (or OBD2 simulator), starting the engine, and verifying that gauge values change in response to throttle input, delivering real-time vehicle insight.

**Acceptance Scenarios**:

1. **Given** the app is connected to a vehicle, **When** the user opens the Dashboard, **Then** live sensor values (RPM, speed, coolant temp) are displayed and update at least once per second
2. **Given** the dashboard is showing live data, **When** the driver accelerates, **Then** the RPM and speed gauges increase in real-time
3. **Given** the dashboard is active, **When** a sensor value exceeds a warning threshold (e.g., coolant temp > 110°C), **Then** the gauge visually indicates a warning state

---

### User Story 3 - Read and Understand Diagnostic Trouble Codes (Priority: P1)

The user navigates to a Diagnostics screen, taps "Scan for Codes", and the app retrieves all active DTCs from the vehicle's ECU. Each code is displayed with its standard description. The user can tap a code to see a plain-language explanation of what it means, how serious it is, and what to do about it.

**Why this priority**: Reading DTCs is the primary reason most consumers use an OBD2 app — they want to know why their check engine light is on. Providing both the code and a human-friendly explanation delivers immediate, actionable value.

**Independent Test**: Can be tested by connecting to a vehicle with active DTCs (or a simulator with injected codes) and verifying code retrieval and display, delivering diagnostic clarity without a mechanic visit.

**Acceptance Scenarios**:

1. **Given** the app is connected, **When** the user taps "Scan for Codes", **Then** all active DTCs are retrieved and displayed as a list within 5 seconds
2. **Given** DTCs are displayed, **When** the user taps a specific code (e.g., P0301), **Then** a detail view shows the standard description ("Cylinder 1 Misfire Detected")
3. **Given** no DTCs are present, **When** the user scans, **Then** a "No trouble codes found" message is shown
4. **Given** DTCs are displayed, **When** the user taps "Clear Codes", **Then** a confirmation dialog warns that this resets the check engine light, and upon confirmation the codes are cleared from the ECU

---

### User Story 4 - AI-Powered Diagnostic Analysis (Priority: P2)

After scanning DTCs, the user taps "AI Diagnosis" on a code or set of codes. The app sends the DTC codes along with current sensor data and vehicle info to an AI service, which returns a plain-language analysis: what's likely wrong, severity level, estimated repair urgency, and suggested next steps. The user can also open a chat interface to ask follow-up questions about their vehicle.

**Why this priority**: AI analysis transforms raw codes into actionable advice, differentiating IronDx from basic OBD2 readers. It requires a working connection and DTC reading (P1 stories) as prerequisites.

**Independent Test**: Can be tested by having active DTCs and internet connectivity, tapping AI Diagnosis, and verifying a meaningful, context-aware response is displayed, delivering expert-level car advice to non-mechanics.

**Acceptance Scenarios**:

1. **Given** DTCs are displayed and internet is available, **When** the user taps "AI Diagnosis", **Then** an analysis including severity, likely cause, and recommended action is shown within 15 seconds
2. **Given** an AI analysis is displayed, **When** the user types a follow-up question in the chat (e.g., "Is it safe to drive?"), **Then** the AI responds using the vehicle's current context
3. **Given** no internet is available, **When** the user taps "AI Diagnosis", **Then** the app shows the offline DTC description and a message that AI analysis requires internet
4. **Given** the user opens the AI chat, **When** they ask a general vehicle question (e.g., "When should I change my oil?"), **Then** the AI responds using stored vehicle profile data

---

### User Story 5 - Trip Recording and History (Priority: P2)

The user can start and stop trip recording. While recording, the app logs sensor data (speed, RPM, fuel consumption estimates, distance). After a trip, the user sees a summary: distance traveled, duration, average speed, estimated fuel usage, and a driving efficiency score. Past trips are stored and viewable in a Trip History screen.

**Why this priority**: Trip recording provides ongoing value beyond one-time diagnostics. It builds a historical picture of vehicle usage and driving habits. Requires a working data pipeline (P1) as a prerequisite.

**Independent Test**: Can be tested by starting a recording, driving (or simulating) for a period, stopping, and verifying the trip summary shows accurate aggregated data, delivering driving insight and fuel tracking.

**Acceptance Scenarios**:

1. **Given** the app is connected, **When** the user taps "Start Trip", **Then** recording begins and a trip timer is visible
2. **Given** a trip is recording, **When** the user taps "Stop Trip", **Then** a trip summary is displayed with distance, duration, average speed, and estimated fuel usage
3. **Given** past trips exist, **When** the user opens Trip History, **Then** all previous trips are listed in chronological order with key stats
4. **Given** the connection drops during recording, **When** it reconnects, **Then** the trip continues recording without data loss for the reconnected period

---

### User Story 6 - Vehicle Profile and VIN Decode (Priority: P3)

Upon first connection, the app reads the Vehicle Identification Number (VIN) from the ECU and decodes it to identify the year, make, model, and engine type. This information is stored as a vehicle profile that the user can view and that provides context for AI diagnostics and maintenance recommendations.

**Why this priority**: Vehicle identification enriches the AI context and enables model-specific advice, but the app remains functional without it. It's a quality-of-life improvement that enhances other features.

**Independent Test**: Can be tested by connecting to a vehicle, reading the VIN, and verifying the decoded make/model/year matches the actual vehicle, delivering automatic vehicle identification.

**Acceptance Scenarios**:

1. **Given** the app connects to a new vehicle for the first time, **When** the connection is established, **Then** the VIN is read and decoded to show year, make, model, and engine
2. **Given** a vehicle profile exists, **When** the user opens Vehicle Profile, **Then** vehicle details and connection history are displayed
3. **Given** the VIN cannot be read (older vehicle or unsupported ECU), **When** the connection is made, **Then** the user is prompted to manually enter vehicle details

---

### User Story 7 - Real-Time Anomaly Detection (Priority: P3)

While the dashboard is active, an on-device AI model continuously evaluates sensor readings for anomalous patterns (unusual RPM fluctuations, abnormal coolant temperature trends, erratic throttle behavior). When an anomaly is detected, the user receives an in-app alert with a description of what was noticed.

**Why this priority**: Proactive alerting adds safety value beyond reactive code reading, but requires both a trained model and a stable data pipeline. It's a differentiating feature best added after core functionality is proven.

**Independent Test**: Can be tested by feeding known anomalous sensor patterns (from a simulator or recorded data) into the anomaly detector and verifying alerts fire correctly, delivering proactive vehicle health monitoring.

**Acceptance Scenarios**:

1. **Given** the dashboard is active and anomaly detection is enabled, **When** sensor readings deviate significantly from normal patterns, **Then** an alert notification appears within 5 seconds
2. **Given** an anomaly alert is displayed, **When** the user taps it, **Then** a detail view shows which sensors triggered the alert and recommended actions
3. **Given** the vehicle is operating normally, **When** the dashboard is active, **Then** no false alerts are generated during normal driving conditions

---

### Edge Cases

- What happens when the OBD2 adapter supports only a subset of PIDs? The app displays "Not Supported" for unavailable sensors and only shows data for supported PIDs.
- How does the system handle an adapter that responds slowly or with garbled data? The app applies timeouts per command (2 seconds) and retries once. If still failing, marks the PID as unavailable and continues with others.
- What happens when the user switches between vehicles? The app detects a new VIN and creates a separate vehicle profile, keeping data isolated per vehicle.
- How does the system handle Android 12+ Bluetooth permission changes? The app requests `BLUETOOTH_SCAN` and `BLUETOOTH_CONNECT` runtime permissions and guides the user if denied.
- What happens if the user force-closes the app during trip recording? On next launch, the app detects an incomplete trip and offers to save partial data or discard.
- How does the system handle OBD2 protocol differences (CAN, ISO, KWP)? The ELM327 adapter handles protocol negotiation via `ATSP0` (automatic protocol detection). The app does not need to specify protocol manually.

## Requirements *(mandatory)*

### Functional Requirements

#### Connection
- **FR-001**: System MUST scan for and display available OBD2 adapters via Bluetooth Classic (Android), BLE (Android and iOS), and WiFi (iOS)
- **FR-002**: System MUST establish and maintain a connection to an ELM327-compatible OBD2 adapter
- **FR-003**: System MUST initialize the ELM327 adapter with standard AT commands (ATZ, ATE0, ATSP0) before requesting vehicle data
- **FR-004**: System MUST detect when the adapter connection is lost and notify the user with a reconnection option
- **FR-005**: System MUST automatically select the appropriate transport method based on the device platform and adapter type

#### Live Data
- **FR-006**: System MUST read standard OBD2 Mode 01 PIDs (RPM, vehicle speed, coolant temperature, throttle position, engine load, MAF, intake air temperature, fuel system status, O2 sensor readings)
- **FR-007**: System MUST decode raw hexadecimal PID responses into human-readable values with correct units
- **FR-008**: System MUST update live sensor data on the dashboard at a minimum rate of once per second per visible PID
- **FR-009**: System MUST visually indicate when a sensor value enters a warning range

#### Diagnostics
- **FR-010**: System MUST read active Diagnostic Trouble Codes via OBD2 Mode 03
- **FR-011**: System MUST display each DTC with its standard SAE description from a bundled offline database
- **FR-012**: System MUST allow the user to clear DTCs via OBD2 Mode 04 with a confirmation prompt
- **FR-013**: System MUST read freeze frame data via OBD2 Mode 02 for the triggering DTC

#### AI Analysis
- **FR-014**: System MUST send DTCs and current sensor context to a cloud AI service for plain-language diagnostic analysis
- **FR-015**: System MUST provide a conversational chat interface where users can ask follow-up questions about their vehicle
- **FR-016**: System MUST include vehicle profile, active DTCs, and recent sensor data as context in every AI request
- **FR-017**: System MUST degrade gracefully when offline — showing bundled DTC descriptions and cached AI responses, with a prompt to connect for full AI features
- **FR-018**: System MUST run an on-device anomaly detection model against live sensor data and alert the user when anomalies are detected

#### Trip Recording
- **FR-019**: System MUST allow the user to start and stop trip recording while connected
- **FR-020**: System MUST log sensor data during a trip and compute summary statistics (distance, duration, average speed, estimated fuel usage)
- **FR-021**: System MUST persist all trip data locally and display it in a Trip History view

#### Vehicle Profile
- **FR-022**: System MUST read the Vehicle Identification Number via OBD2 Mode 09 and decode it into year, make, model, and engine information
- **FR-023**: System MUST store vehicle profiles locally and associate trip data, DTC history, and AI chat history per vehicle

#### Security & Privacy
- **FR-024**: System MUST store all API keys and sensitive credentials in platform-provided secure storage
- **FR-025**: System MUST keep all vehicle data on-device by default; cloud AI calls transmit only the minimum context needed for analysis
- **FR-026**: System MUST request only the permissions necessary for OBD2 connectivity (Bluetooth, Location for BT scanning) and explain each permission to the user

### Key Entities

- **Vehicle**: Represents a physical car identified by VIN. Key attributes: VIN, year, make, model, engine type, first connected date. A vehicle has many trips, DTC events, and chat conversations.
- **OBD2 Connection**: Represents an active link to an adapter. Key attributes: transport type (BT Classic, BLE, WiFi), adapter identifier, connection status, supported PIDs. Belongs to one vehicle session.
- **Sensor Reading**: A single data point from a vehicle PID. Key attributes: PID identifier, decoded value, unit, timestamp. Belongs to a trip or a live session.
- **Diagnostic Trouble Code (DTC)**: A fault code read from the ECU. Key attributes: code string (e.g., P0301), SAE description, AI analysis, severity, timestamp. Belongs to a vehicle.
- **Trip**: A recorded driving session. Key attributes: start time, end time, distance, average speed, fuel estimate, driving score. Belongs to a vehicle and contains many sensor readings.
- **AI Conversation**: A chat thread between the user and the AI about their vehicle. Key attributes: messages (role + content), vehicle context snapshot, timestamp. Belongs to a vehicle.
- **Anomaly Alert**: A detected abnormal sensor pattern. Key attributes: triggering sensors, anomaly score, description, recommended action, timestamp. Belongs to a trip or session.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Users can connect to their OBD2 adapter and see live RPM on screen within 30 seconds of opening the app
- **SC-002**: Live dashboard values update at least once per second with no perceptible lag during normal driving
- **SC-003**: DTC scan retrieves and displays all active codes within 5 seconds of user request
- **SC-004**: AI diagnostic analysis returns a useful, plain-language response within 15 seconds of request
- **SC-005**: 90% of users can successfully connect to their adapter and read live data on first attempt without external help
- **SC-006**: Trip recording captures at least 95% of sensor data points during a recording session (no more than 5% data gaps)
- **SC-007**: The app functions for all core features (connection, live data, DTCs, trip recording) without internet access
- **SC-008**: The app runs on Android 8.0+ and iOS 14+ without platform-specific crashes

## Assumptions

- Users have an ELM327-compatible OBD2 adapter (Bluetooth Classic, BLE, or WiFi). The app does not support proprietary non-ELM327 protocols.
- Vehicles are OBD2-compliant (1996+ model year for US, 2001+ for EU gasoline, 2004+ for EU diesel). Pre-OBD2 vehicles are out of scope.
- The Google Gemini API is used as the primary cloud AI provider. The app abstracts the AI provider interface to allow future alternatives.
- On-device anomaly detection uses a pre-trained TensorFlow Lite model. Training the model is outside the scope of this feature; a baseline model will be bundled.
- WiFi OBD2 adapters connect via a known IP address (typically 192.168.0.10:35000). Users may need to configure this in Settings if their adapter uses a non-standard address.
- Fuel consumption estimates are calculated from MAF sensor data and stoichiometric ratios. Accuracy depends on PID availability and may vary across vehicles.
