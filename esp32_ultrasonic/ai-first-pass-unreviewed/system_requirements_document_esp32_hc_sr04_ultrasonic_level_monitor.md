# System Requirements Document (SyRD)

## Subsystem: ESP32-S3 Non-Contact Ultrasonic Reagent & Waste Level Sidecar Monitor

* **Document ID:** `SYRD-IVD-ULTRASONIC-002`
* **Version:** `1.0 (Draft for Architecture & V&V Review)`
* **Reference Case Study:** Random Nerd Tutorials — *ESP32 with HC-SR04 Ultrasonic Sensor* (`case_study_esp32_hcsr04_ultrasonic.md`)
* **Linked Risk / Threat Artifacts:** `iso14971_p1_p2_hazard_analysis_hcsr04_v1.xlsx` (`HAZ-001`–`HAZ-010`), `threat_model_cvss_analysis_hcsr04_v1.xlsx` (`TM-001`–`TM-010`)
* **Applicable Standards & Guidance:** IEC 62304, ISO 14971, FDA QMSR / ISO 13485, FDA Section 524B / IEC 81001-5-1

---

## 1. Purpose, Scope, and System Context

### 1.1 Purpose
This System Requirements Document (SyRD) defines the verifiable functional, non-functional, cybersecurity, and risk-mitigation requirements for the **ESP32-S3 Ultrasonic Liquid-Level Sidecar Monitor** (`LEVEL-MCU`) operating alongside a primary benchtop IVD analyzer controller (`HOST-CTRL`).

### 1.2 Scope & Architectural Boundaries
`LEVEL-MCU` measures the air-gap distance from the top lid of a bulk reagent carboy or liquid biohazard waste container to the fluid surface using a $40\text{ kHz}$ ultrasonic transducer (`US-SENSOR`, HC-SR04 class) and reports structured level telemetry and fault flags to `HOST-CTRL`.
* **Included in Scope:** Electrical level shifting/protection, non-blocking ultrasonic trigger/echo capture, timeout and dead-zone discrimination, median filtering and temperature compensation, optional local diagnostic OLED handling, authenticated `HOST-CTRL` telemetry framing, and hardware fault signaling.
* **Excluded from Scope (Owned by `HOST-CTRL` / Analyzer System):** Primary closed-loop fluidic aspiration/dispense control, clinical assay calculation, and primary physical waste-overflow shutoff interlocks (independent binary float/optical high-level switch).
* **Safety & Segregation Stance:** `LEVEL-MCU` provides **advisory continuous fill-level telemetry** (IEC 62304 Class A/B equivalence) and is architecturally segregated from primary Class C fluidic dispense and overflow shutoff interlocks.

---

## 2. Verification Methods & Conventions

* **`[Test]`:** Automated or benchtop hardware/software execution with measurable pass/fail criteria.
* **`[Analysis]`:** Electrical, acoustic, timing budget, memory map, or failure-mode calculation.
* **`[Inspection]`:** Review of schematics, source code, build scripts, or release artifacts.
* **`[Demonstration]`:** Controlled operational walkthrough showing required state transitions or operator/host behavior.

---

## 3. Functional Requirements (`REQ-FUNC`)

### `REQ-FUNC-001` — Non-Blocking Ultrasonic Trigger & Echo Capture
The `LEVEL-MCU` **SHALL** generate a $10\ \mu\text{s}$ ($\pm 1\ \mu\text{s}$) ultrasonic trigger pulse at a nominal measurement cadence of $5\text{ Hz}$ ($\Delta t = 200\text{ ms}$) and measure return echo pulse width using a hardware capture/timer peripheral (RMT or MCPWM) with a bounded hardware timeout of $30\text{ ms}$, without blocking CPU execution.
* **Verification:** `[Test]` Capture `Trig` and `Echo` waveforms on an oscilloscope and measure trigger width ($10\ \mu\text{s} \pm 1\ \mu\text{s}$), cadence ($200\text{ ms} \pm 5\text{ ms}$), and worst-case CPU task blocking time ($\le 0.5\text{ ms}$ during flight time).

### `REQ-FUNC-002` — Explicit Timeout & Blind-Zone Discrimination
When the echo capture peripheral times out (`duration == 0` or $> 30\text{ ms}$) or measures a pulse corresponding to a distance inside the transducer near-field blind zone ($< 2.5\text{ cm}$) or beyond container depth ($> D_{\max}$), the `LEVEL-MCU` **SHALL** classify the sample as `INVALID_PING` (`SENSOR_TIMEOUT` or `OUT_OF_RANGE`) and **SHALL NOT** report a computed distance of $0.0\text{ cm}$.
* **Verification:** `[Test]` Disconnect the `Echo` line, obstruct the transducer at $1.0\text{ cm}$, and aim at an open-room absorber; verify $100\%$ of affected pings are flagged invalid and never emit `0.0 cm` valid level telemetry.

### `REQ-FUNC-003` — Multi-Ping Median Filtering & Environmental Compensation
The `LEVEL-MCU` **SHALL** compute reported air-gap distance and liquid fill volume from a sliding median filter of $M = 5$ valid consecutive pings, applying temperature-compensated speed-of-sound calculation $c(T) = 331.3 + 0.606 \cdot T_{\text{amb}}$ (using ambient temperature telemetry when valid, or a bounded nominal fallback with wider uncertainty margin).
* **Verification:** `[Test]` Inject 1 synthetic outlier pulse width into every 5-ping window across varying simulated ambient temperatures ($15^\circ\text{C}$ to $35^\circ\text{C}$) and verify single-ping spikes are rejected and distance error stays within $\pm 3\text{ mm}$ over a $5\text{–}50\text{ cm}$ range.

### `REQ-FUNC-004` — Structured Telemetry Frame Transmission to `HOST-CTRL`
The `LEVEL-MCU` **SHALL** transmit a structured level telemetry frame to `HOST-CTRL` every $1,000\text{ ms}$ ($\pm 20\text{ ms}$), containing `frame_seq_id`, `timestamp_ms`, `filtered_distance_mm`, `fill_percent`, `sensor_health_quality`, and `status_flags`.
* **Verification:** `[Test]` Capture $1,000$ consecutive frames on the `HOST-CTRL` interface and verify transmission cadence ($1,000\text{ ms} \pm 20\text{ ms}$) and field schema conformance.

### `REQ-FUNC-005` — Graceful Degradation on Optional OLED Peripheral Failure
If the optional local $\text{I}^2\text{C}$ OLED diagnostic display fails initialization or disconnects at runtime, the `LEVEL-MCU` **SHALL** log a non-critical `DISPLAY_FAULT` flag and continue ultrasonic level measurement and `HOST-CTRL` telemetry uninterrupted without entering an infinite halt loop.
* **Verification:** `[Test]` Boot and run `LEVEL-MCU` with the $\text{I}^2\text{C}$ OLED disconnected and shorted; verify telemetry frames continue at nominal $1\text{ Hz}$ rate with `DISPLAY_FAULT` asserted.

---

## 4. Non-Functional Requirements (`REQ-NF`)

### `REQ-NF-001` — Electrical Voltage Compatibility & Overvoltage Protection
The hardware interface between the $5\text{ V}$ `US-SENSOR` (`Echo` output) and the $3.3\text{ V}$ `LEVEL-MCU` GPIO input **SHALL** limit steady-state and transient pin voltage to $\le 3.3\text{ V}$ (within datasheet $V_{IH}/V_{DD}+0.3\text{ V}$ absolute maximum ratings) across operating temperatures of $10^\circ\text{C}\text{–}45^\circ\text{C}$.
* **Verification:** `[Analysis]` + `[Test]` Review level-shifter/divider schematic tolerances and probe the MCU `Echo` GPIO pin with an oscilloscope during $5.25\text{ V}$ sensor supply operation to confirm peak voltage $\le 3.35\text{ V}$.

### `REQ-NF-002` — Deterministic Memory & Stack Headroom
The `LEVEL-MCU` firmware **SHALL** perform zero dynamic heap allocations after initialization (`malloc`/`free` count $= 0$ in steady state) and maintain internal SRAM usage $\le 70\%$ with $\ge 256\text{ bytes}$ free stack margin per FreeRTOS task over a $72\text{-hour}$ continuous run.
* **Verification:** `[Analysis]` + `[Test]` Inspect linker memory map, instrument heap hooks, and query RTOS task stack high-water marks after $72\text{ hours}$.

### `REQ-NF-003` — Hardware Watchdog & Task Liveness Supervision
The `LEVEL-MCU` **SHALL** supervise ultrasonic acquisition and host communication tasks via a hardware watchdog timer ($\le 500\text{ ms}$ timeout) that resets the MCU into a fault-signaling state if any supervised task stalls.
* **Verification:** `[Test]` Inject an artificial task hang in the acquisition task and verify hardware watchdog reset and fault flag recovery within $\le 500\text{ ms}$.

### `REQ-NF-004` — Reproducible Builds & SOUP / SBOM Governance
Every release firmware build **SHALL** be generated from pinned source and library versions with an accompanying CycloneDX/SPDX Software Bill of Materials (SBOM) documenting all third-party/SOUP components.
* **Verification:** `[Inspection]` + `[Test]` Rebuild in CI from clean checkout and verify deterministic binary SHA-256 hash and complete SBOM artifact.

---

## 5. Cybersecurity Requirements (`REQ-SEC` — FDA 524B / IEC 81001-5-1)

### `REQ-SEC-001` — Authenticated & Integrity-Protected Host Telemetry
All telemetry frames sent from `LEVEL-MCU` to `HOST-CTRL` **SHALL** include a monotonic `frame_seq_id` and cryptographic integrity tag (`HMAC-SHA256` or authenticated framing) so spoofed, replayed, or corrupted frames are rejected.
* **Verification:** `[Test]` Inject modified payload bytes and replayed frames on the serial link; verify $100\%$ rejection and security fault logging.

### `REQ-SEC-002` — Secure Boot & Flash Encryption
Production `LEVEL-MCU` units **SHALL** enforce hardware Secure Boot v2 and Flash Encryption so unsigned firmware or tampered container calibration tables cannot execute.
* **Verification:** `[Test]` Attempt to boot a firmware image with a $1\text{-bit}$ signature modification and verify boot rejection.

### `REQ-SEC-003` — Production Debug & ROM Bootloader Lockout
Production `LEVEL-MCU` units **SHALL** permanently disable JTAG and UART ROM download mode via eFuses and remove verbose plaintext diagnostic prints from the operational UART interface.
* **Verification:** `[Inspection]` + `[Test]` Attempt JTAG attachment and ROM bootloader entry on a production-provisioned unit and verify access is blocked.

### `REQ-SEC-004` — Capture Edge-Rate Limiting & Malformed Input Resilience
The `LEVEL-MCU` **SHALL** enforce hardware/ISR edge-rate limiting on the `Echo` capture pin and fixed-length bounded parsing on incoming UART messages so EMI bursts, floating pins, or malformed packets cannot cause interrupt storms or buffer overflows.
* **Verification:** `[Test]` Inject a $100\text{ kHz}$ square wave onto `Echo` and send oversized/malformed UART frames while verifying telemetry timing remains within `REQ-FUNC-004` bounds.

### `REQ-SEC-005` — Non-Volatile Fault & Security Event Audit Log
The `LEVEL-MCU` **SHALL** record boot verification failures, authentication errors, watchdog resets, and persistent sensor timeouts with monotonic sequence IDs and timestamps in a bounded audit log retrievable by `HOST-CTRL`.
* **Verification:** `[Demonstration]` + `[Test]` Trigger fault and security events and verify sequential log entries with accurate timestamps.

---

## 6. Risk Mitigation Requirements from Unacceptable Risks (`REQ-RISK`)

### `REQ-RISK-001` — Hardware 5V-to-3.3V Level Shifting *(Mitigates `HAZ-003` / `R-01`)*
The `LEVEL-MCU` hardware **SHALL** incorporate a dedicated voltage-level translation stage between the `US-SENSOR` `Echo` output and MCU GPIO input to prevent overvoltage GPIO latch-up or progressive pin failure.
* **Verification:** `[Inspection]` + `[Test]` Schematic inspection and oscilloscope peak-voltage verification ($\le 3.35\text{ V}$).

### `REQ-RISK-002` — Independent Deterministic High-Level Overflow Switch *(Mitigates `HAZ-001`, `HAZ-004` / `R-03`, `R-04`)*
For biohazard waste containers or critical reservoirs, ultrasonic level telemetry **SHALL** operate strictly as continuous advisory gauging and **SHALL** be paired with an independent, deterministic binary high-level switch (optical or float) wired to `HOST-CTRL` to enforce hard overflow shutoff.
* **Verification:** `[Analysis]` + `[Test]` System architecture review and fault-injection test where ultrasonic telemetry is forced to report $50\%$ full while the binary high-level switch triggers, verifying immediate `HOST-CTRL` dispense inhibition.

### `REQ-RISK-003` — Mechanical Dead-Zone Standoff & Echo-Loss Fault Latching *(Mitigates `HAZ-002`, `HAZ-006` / `R-02`, `R-03`)*
The transducer mounting geometry **SHALL** maintain a physical air-gap standoff $\ge 3.5\text{ cm}$ above maximum fluid fill height, and `LEVEL-MCU` **SHALL** latch `SENSOR_FAULT` and assert `nFAULT_LEVEL` if $\ge 3$ consecutive pings fail validation within a $1.0\text{ s}$ reporting window.
* **Verification:** `[Inspection]` + `[Test]` Mechanical drawing inspection ($\ge 3.5\text{ cm}$ standoff) and 3-consecutive-timeout fault-injection test verifying `SENSOR_FAULT` assertion within $\le 1.0\text{ s}$.

### `REQ-RISK-004` — Stale-Frame Detection & Fail-Safe on `HOST-CTRL` *(Mitigates `HAZ-007` / `TM-004`)*
`HOST-CTRL` **SHALL** monitor `frame_seq_id` and `timestamp_ms` from `LEVEL-MCU` and mark fluid-level telemetry as `STALE/UNAVAILABLE` (triggering operator alert / pausing non-emergency batch start) if no valid authenticated frame arrives within $3,000\text{ ms}$.
* **Verification:** `[Test]` Disconnect the UART link between `LEVEL-MCU` and `HOST-CTRL` and verify `HOST-CTRL` transitions sidecar level state to `STALE/UNAVAILABLE` within $\le 3,000\text{ ms}$.

---

## 7. Requirement Traceability Matrix (Summary)

| Requirement ID | Category | Linked Hazard / Threat IDs | Verification Method |
| :--- | :--- | :--- | :--- |
| `REQ-FUNC-001` | Functional | `HAZ-002` / `R-02` | `[Test]` |
| `REQ-FUNC-002` | Functional | `HAZ-002`, `HAZ-006` / `R-03` | `[Test]` |
| `REQ-FUNC-003` | Functional | `HAZ-001`, `HAZ-005` / `R-04` | `[Test]` |
| `REQ-FUNC-004` | Functional | `HAZ-007` | `[Test]` |
| `REQ-FUNC-005` | Functional | `HAZ-004` / `R-05` | `[Test]` |
| `REQ-NF-001` | Non-Functional | `HAZ-003` / `R-01` | `[Analysis]`, `[Test]` |
| `REQ-NF-002` | Non-Functional | `R-06` | `[Analysis]`, `[Test]` |
| `REQ-NF-003` | Non-Functional | `HAZ-002` / `R-02` | `[Test]` |
| `REQ-NF-004` | Non-Functional | `TM-007` / `R-06` | `[Inspection]`, `[Test]` |
| `REQ-SEC-001` | Cybersecurity | `TM-001`, `TM-009` | `[Test]` |
| `REQ-SEC-002` | Cybersecurity | `TM-002` | `[Test]` |
| `REQ-SEC-003` | Cybersecurity | `TM-003`, `TM-006` | `[Inspection]`, `[Test]` |
| `REQ-SEC-004` | Cybersecurity | `TM-004`, `TM-005` | `[Test]` |
| `REQ-SEC-005` | Cybersecurity | `TM-008` | `[Demonstration]`, `[Test]` |
| `REQ-RISK-001` | Risk Mitigation | `HAZ-003` / `R-01` | `[Inspection]`, `[Test]` |
| `REQ-RISK-002` | Risk Mitigation | `HAZ-001`, `HAZ-004`, `HAZ-008` / `R-03`, `R-04` | `[Analysis]`, `[Test]` |
| `REQ-RISK-003` | Risk Mitigation | `HAZ-002`, `HAZ-006` / `R-02`, `R-03` | `[Inspection]`, `[Test]` |
| `REQ-RISK-004` | Risk Mitigation | `HAZ-007` / `TM-004` | `[Test]` |