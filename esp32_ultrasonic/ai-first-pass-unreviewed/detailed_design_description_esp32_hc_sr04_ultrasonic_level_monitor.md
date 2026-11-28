# Detailed Design Description (DDD)

## Subsystem: ESP32-S3 Non-Contact Ultrasonic Reagent & Waste Level Sidecar Monitor

* **Document ID:** `DDD-IVD-ULTRASONIC-002`
* **Version:** `1.0 (Draft for Design & V&V Review)`
* **Parent Specification:** `SYRD-IVD-ULTRASONIC-002` (System Requirements Document)
* **Linked Risk / Threat Artifacts:** `iso14971_p1_p2_hazard_analysis_hcsr04_v1.xlsx` (`HAZ-001`–`HAZ-010`), `threat_model_cvss_analysis_hcsr04_v1.xlsx` (`TM-001`–`TM-010`)
* **Applicable Standards & Guidance:** IEC 62304, ISO 14971, FDA QMSR / ISO 13485, FDA Section 524B / IEC 81001-5-1

---

## 1. Purpose, Scope & Architectural Baseline

### 1.1 Purpose
This Detailed Design Description (DDD) defines the hardware circuits, mechanical standoff constraints, FreeRTOS software architecture, RMT capture timing, median/thermal signal processing, security controls, and fault state machine implementing `SYRD-IVD-ULTRASONIC-002`.

### 1.2 Architectural Segregation & System Context
`LEVEL-MCU` operates as an **advisory continuous fluid-level monitor** for reagent carboys or liquid waste reservoirs inside an automated IVD analyzer.
* **Primary Safety Segregation (`REQ-RISK-002`):** Continuous ultrasonic telemetry from `LEVEL-MCU` feeds inventory forecasting and early operator warnings on `HOST-CTRL`. Hard overflow prevention on waste carboys is enforced independently by a deterministic binary float/optical high-level switch wired directly to `HOST-CTRL`.

---

## 2. Hardware Detailed Design

### 2.1 Hardware Block Diagram (Textual)

```
+-----------------------------------------------------------------------+
|                         IVD ANALYZER CHASSIS                          |
|                                                                       |
|  +-------------------------------+   Galvanic Isolation Barrier       |
|  |          HOST-CTRL            |   (Digital Isolator + ISO DC/DC)   |
|  | (Main Analyzer Controller &   |<====[ Isolated UART (115.2k) ]=====|
|  |  Independent Float Interlock) |<----[ nFAULT_LEVEL (Open-Drain) ]--|
|  +-------------------------------+                                    |
|                 ^                                                     |
|                 | Direct Hardwired Interlock                          |
|  +--------------+----------------+                                    |
|  | Binary Float / Optical Switch | (Independent High-Level Cutoff)    |
|  +-------------------------------+                                    |
|                                                                       |
|  +-----------------------------------------------------------------+  |
|  |                      LEVEL-MCU (ESP32-S3)                       |  |
|  |                                                                 |  |
|  |  +------------------------+      +---------------------------+  |  |
|  |  |  RMT Hardware Capture  |      |   FreeRTOS Application    |  |  |
|  |  |  - CH0 TX: 10us Trig   |----->|   - tsk_ping_acq (200ms)  |  |  |
|  |  |  - CH1 RX: 30ms WDT    |      |   - 5-Ping Median Filter  |  |  |
|  |  +------------------------+      |   - Temp Comp & Geometry  |  |  |
|  |       ^              |           |   - HMAC Frame & Audit    |  |  |
|  |       |              |           +---------------------------+  |  |
|  +-------|--------------|------------------------------------------+  |
|          |              |                                             |
|  +-------|--------------|------------------------------------------+  |
|  |  Level Translation & Protection Stage (`REQ-NF-001`, `RISK-001`)|  |
|  |  - Echo: 5V -> 3.3V Level Shifter / Precision Divider + TVS     |  |
|  |  - Trig: 3.3V -> 5V Schmitt Buffer                              |  |
|  +-------|--------------|------------------------------------------+  |
|          |              | Shielded Twisted-Pair Harness               |
|  +-------|--------------|------------------------------------------+  |
|  |  Reservoir Lid (>= 3.5 cm Mechanical Standoff, `REQ-RISK-003`)  |  |
|  |  US-SENSOR (40 kHz Ultrasonic Transducer Module, 5V Rail)       |  |
|  +-----------------------------------------------------------------+  |
+-----------------------------------------------------------------------+
```

### 2.2 Hardware Interfaces & Electrical Protections
* **MCU (`U1`):** Dual-core `ESP32-S3` module with hardware SHA-256/AES acceleration, Secure Boot v2, Flash Encryption, and eFuse security controls.
* **5V-to-3.3V Level Translation Stage (`U2` — `REQ-NF-001`, `REQ-RISK-001`):**
  * **`Echo` Path (`5 V` $\rightarrow$ `3.3 V`):** Buffered unidirectional level shifter (e.g., `74LVC1T45` powered at $3.3\text{ V}$ on B-side, $5\text{ V}$-tolerant A-side) with series $100\ \Omega$ damping resistor and $3.3\text{ V}$ low-capacitance TVS diode, guaranteeing `GPIO 18` peak input $\le 3.35\text{ V}$.
  * **`Trig` Path (`3.3 V` $\rightarrow$ `5 V`):** Schmitt-trigger buffer (`74AHCT1G125`) ensuring clean $5\text{ V}$ TTL drive across the reservoir lid harness.
* **Mechanical Standoff & Acoustic Baffle (`REQ-RISK-003`):**
  * Transducer is mounted inside a recessed acoustic waveguide/standoff collar on the carboy lid such that maximum physical liquid level remains $\ge 3.5\text{ cm}$ below the transducer face (well outside the $2.0\text{ cm}$ near-field blind zone).
* **Galvanic Isolation & Fault Signaling (`J1`):**
  * UART TX/RX (`115200 baud`, `8N1`) isolated via a dual-channel digital isolator (`ISO7721` class) to eliminate pump/solenoid ground loops.
  * `nFAULT_LEVEL` open-drain line pulled up on `HOST-CTRL` side, pulled low immediately on MCU reset, brownout, or latched `SENSOR_FAULT`.
* **Debug & Production Lockout (`REQ-SEC-003`):**
  * Production units burn eFuses to disable JTAG and UART ROM download mode; engineering verification units leave debug enabled for V&V instrumentation.

---

## 3. Software Detailed Design

### 3.1 RMT Hardware Peripheral Configuration (`REQ-FUNC-001`, `REQ-SEC-004`)
Blocking `pulseIn()` is eliminated in favor of the ESP32-S3 **Remote Control Transceiver (RMT)** peripheral clocked at $1\text{ MHz}$ ($1\ \mu\text{s}$ tick resolution):
* **RMT TX Channel (`GPIO 5`):** Hardware-timed $2\ \mu\text{s}$ low $\rightarrow$ $10\ \mu\text{s}$ high $\rightarrow$ low pulse with zero CPU bit-banging jitter.
* **RMT RX Channel (`GPIO 18`):** Configured with hardware glitch filter (rejecting pulses $< 50\ \mu\text{s}$ caused by EMI spikes per `REQ-SEC-004`) and hardware idle threshold timeout of $30,000\ \mu\text{s}$ ($30\text{ ms}$, corresponding to $\approx 5.1\text{ m}$ round-trip). When no echo arrives within $30\text{ ms}$, the RMT peripheral automatically terminates reception and fires an RX-done event with `duration = 0`.

### 3.2 FreeRTOS Task & Static Memory Architecture (`REQ-NF-002`, `REQ-NF-003`)
All tasks, queues, ring buffers, and audit logs use static allocation (`xTaskCreateStatic`, `xQueueCreateStatic`) so steady-state heap allocation count is strictly zero.

| Task Name | Priority | Period / Trigger | Responsibilities |
| :--- | :--- | :--- | :--- |
| `tsk_ping_acq` | High (`+4`) | Periodic $200\text{ ms}$ ($5\text{ Hz}$) | Triggers RMT TX/RX ping; validates echo duration (`REQ-FUNC-002`); updates 5-ping median window and quality counters (`REQ-FUNC-003`); asserts `nFAULT_LEVEL` on $\ge 3$ consecutive failures (`REQ-RISK-003`). |
| `tsk_host_comm` | Medium (`+2`) | Periodic $1,000\text{ ms}$ ($1\text{ Hz}$) | Builds authenticated telemetry frame (`REQ-FUNC-004`, `REQ-SEC-001`); parses bounded host commands/temp updates (`REQ-SEC-004`); writes audit log entries (`REQ-SEC-005`). |
| `tsk_oled_diag` | Low (`+1`) | Periodic $1,000\text{ ms}$ | Updates optional $\text{I}^2\text{C}$ OLED using bounded transaction timeouts ($20\text{ ms}$); if $\text{I}^2\text{C}$ NACKs/stalls, sets `DISPLAY_FAULT` and suspends display updates without affecting other tasks (`REQ-FUNC-005`). |
| `tsk_wdt_sup` | High (`+5`) | Periodic $100\text{ ms}$ | Verifies liveness flags from `tsk_ping_acq` and `tsk_host_comm` and feeds the $500\text{ ms}$ hardware Task Watchdog Timer (`REQ-NF-003`). |

### 3.3 Ping Validation, Median Filter & Geometry Conversion (`REQ-FUNC-002`, `REQ-FUNC-003`)
1. **Ping Validation Gate:**
   * Reject if `duration_us == 0` (RMT $30\text{ ms}$ timeout $\rightarrow$ `PING_TIMEOUT`).
   * Compute temperature-compensated speed of sound:
     $$c(T) = 331.3 + 0.606 \cdot T_{\text{amb}}\ \text{m/s}$$
     (using `HOST-CTRL` ambient temperature if fresh within $60\text{ s}$, else nominal $22.0^\circ\text{C}$ with `TEMP_FALLBACK` status bit).
   * Compute raw air-gap distance:
     $$d_{\text{mm}} = \frac{\text{duration\_us} \cdot c(T)}{2000}$$
   * Reject if $d_{\text{mm}} < 25\text{ mm}$ (`NEAR_BLIND_ZONE`) or $d_{\text{mm}} > D_{\text{container\_max}}$ (`OUT_OF_RANGE`).
2. **Sliding 5-Ping Median & Volume Mapping:**
   * Maintain a circular buffer of the last $5$ valid $d_{\text{mm}}$ readings. Sort a local 5-element copy (deterministic 9-comparator sorting network) and select the median (`index 2`) to eliminate single-ping foam/ripple outliers.
   * Convert median air gap to fluid height $h_{\text{fluid}} = D_{\text{empty}} - d_{\text{median}}$ and linear/lookup `fill_percent` ($0.0\%\text{–}100.0\%$).

### 3.4 Authenticated Telemetry Frame & Audit Log (`REQ-SEC-001`, `REQ-SEC-005`)
* **Binary Frame Layout (`32 bytes` fixed length):**
  * `sync` (`2B`: `0xAA55`) | `proto_ver` (`1B`) | `msg_type` (`1B`)
  * `frame_seq_id` (`4B`, `uint32_t` monotonic)
  * `timestamp_ms` (`8B`, `uint64_t`)
  * `filtered_distance_mm` (`2B`, `uint16_t`, `0xFFFF` when invalid)
  * `fill_percent_x10` (`2B`, `uint16_t`, `0–1000`)
  * `status_flags` (`2B` bitmask: `VALID`, `LOW_REAGENT_WARN`, `HIGH_WASTE_WARN`, `SENSOR_FAULT`, `DISPLAY_FAULT`, `TEMP_FALLBACK`)
  * `valid_pings_in_window` (`1B`, `0–5`) | `reserved` (`1B`)
  * `hmac_tag` (`8B`, truncated `HMAC-SHA256` using provisioned device key in encrypted NVS)
* **Audit Ring Buffer:** Fixed `64-entry` NVS-backed ring buffer storing `{seq_id, timestamp_ms, event_code, detail_word}` for boot failures, HMAC mismatches, watchdog resets, and latched sensor faults.

### 3.5 Subsystem State Machine
* **`INIT_POST`:** Verify Secure Boot/flash integrity (`REQ-SEC-002`), load container geometry from signed NVS partition, probe optional OLED once with $20\text{ ms}$ timeout (`REQ-FUNC-005`), initialize RMT channels and watchdog.
* **`MEASURE_NORMAL`:** Execute $5\text{ Hz}$ RMT pings, update 5-ping median filter, transmit authenticated $1\text{ Hz}$ frames, keep `nFAULT_LEVEL` high (inactive).
* **`FAULT_SENSOR_LATCHED`:** Entered if $\ge 3$ consecutive pings fail validation (`REQ-RISK-003`). Asserts `nFAULT_LEVEL` low, sets `SENSOR_FAULT` bit, sets `filtered_distance_mm = 0xFFFF`, and continues emitting $1\text{ Hz}$ fault telemetry frames until $5$ consecutive valid pings restore normal measurement.

---

## 4. Design Traceability to `SYRD-IVD-ULTRASONIC-002`

| Requirement ID | Primary Design Elements (`DDD-IVD-ULTRASONIC-002`) | Linked Hazard / Threat |
| :--- | :--- | :--- |
| `REQ-FUNC-001` | RMT CH0 $10\ \mu\text{s}$ TX + RMT CH1 $30\text{ ms}$ timeout RX at $5\text{ Hz}$ | `HAZ-002` / `R-02` |
| `REQ-FUNC-002` | `duration == 0`, `< 25 mm`, and `> D_max` ping rejection gate | `HAZ-002`, `HAZ-006` / `R-03` |
| `REQ-FUNC-003` | 5-element sorting network median filter + $c(T)$ compensation | `HAZ-001`, `HAZ-005` / `R-04` |
| `REQ-FUNC-004` | `tsk_host_comm` $1\text{ Hz}$ fixed `32-byte` binary telemetry emission | `HAZ-007` |
| `REQ-FUNC-005` | `tsk_oled_diag` bounded $20\text{ ms}$ $\text{I}^2\text{C}$ timeout + `DISPLAY_FAULT` degradation | `HAZ-004` / `R-05` |
| `REQ-NF-001` | `74LVC1T45` $5\text{ V}\rightarrow 3.3\text{ V}$ level shifter + TVS clamp on `Echo` | `HAZ-003` / `R-01` |
| `REQ-NF-002` | Static RTOS/buffer allocation (`malloc == 0` post-init) + stack watermark check | `R-06` |
| `REQ-NF-003` | `tsk_wdt_sup` supervising task heartbeats + $500\text{ ms}$ hardware WDT | `HAZ-002` / `R-02` |
| `REQ-NF-004` | Pinned ESP-IDF/Arduino version manifest + CI CycloneDX SBOM generation | `TM-007` / `R-06` |
| `REQ-SEC-001` | Monotonic `frame_seq_id` + `HMAC-SHA256` tag on `32-byte` telemetry frames | `TM-001`, `TM-009` |
| `REQ-SEC-002` | ESP32-S3 Secure Boot v2 + Flash Encryption + signed config partition | `TM-002` |
| `REQ-SEC-003` | Production eFuse JTAG/ROM bootloader disable + binary protocol only | `TM-003`, `TM-006` |
| `REQ-SEC-004` | RMT $50\ \mu\text{s}$ hardware glitch filter + fixed-size UART parser state machine | `TM-004`, `TM-005` |
| `REQ-SEC-005` | 64-entry NVS-backed monotonic fault & security audit ring buffer | `TM-008` |
| `REQ-RISK-001` | `U2` level-translation stage keeping `GPIO 18` $\le 3.35\text{ V}$ | `HAZ-003` / `R-01` |
| `REQ-RISK-002` | Independent binary float/optical high-level switch wired to `HOST-CTRL` | `HAZ-001`, `HAZ-004`, `HAZ-008` |
| `REQ-RISK-003` | $\ge 3.5\text{ cm}$ mechanical standoff + 3-ping fault latch + `nFAULT_LEVEL` | `HAZ-002`, `HAZ-006` |
| `REQ-RISK-004` | `HOST-CTRL` $3,000\text{ ms}$ sequence/timestamp watchdog $\rightarrow$ `STALE/UNAVAILABLE` | `HAZ-007` / `TM-004` |