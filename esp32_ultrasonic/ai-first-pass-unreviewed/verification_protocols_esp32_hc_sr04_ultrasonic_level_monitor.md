# Software & Hardware Verification Protocols (V&V)

## Subsystem: ESP32-S3 Non-Contact Ultrasonic Reagent & Waste Level Sidecar Monitor

* **Document ID:** `VVTP-IVD-ULTRASONIC-002`
* **Version:** `1.0 (Draft for V&V Execution & Review)`
* **Parent Specifications:** `SYRD-IVD-ULTRASONIC-002` (System Requirements Document) & `DDD-IVD-ULTRASONIC-002` (Detailed Design Description)
* **Linked Risk / Threat Artifacts:** `iso14971_p1_p2_hazard_analysis_hcsr04_v1.xlsx` (`HAZ-001`–`HAZ-010`), `threat_model_cvss_analysis_hcsr04_v1.xlsx` (`TM-001`–`TM-010`)
* **Applicable Standards & Guidance:** IEC 62304 (Software Verification & Release Testing), ISO 14971 (Risk Control Verification), FDA QMSR / ISO 13485, FDA Section 524B / IEC 81001-5-1

---

## 1. Test Environment, Benchtop Instrumentation & Fault-Injection Setup

### 1.1 Hardware & Firmware Under Test (HUT)
* **Engineering V&V Build (`HUT-ENG`):** ESP32-S3 level-sidecar board (`LEVEL-MCU`) with `74LVC1T45` $5\text{ V}\rightarrow 3.3\text{ V}$ `Echo` level shifter, `74AHCT1G125` `3.3 V}\rightarrow 5\text{ V}$ `Trig` buffer, `ISO7721` galvanic UART isolation, `nFAULT_LEVEL` open-drain output, optional $\text{I}^2\text{C}$ OLED display, and test harness/JTAG enabled for stack/heap/watchdog instrumentation.
* **Production-Provisioned Build (`HUT-PROD`):** Unit with hardware Secure Boot v2, Flash Encryption, provisioned HMAC key in encrypted NVS, and eFuses burned to disable JTAG and UART ROM download mode.
* **Host Simulator / Reference Controller (`HOST-SIM`):** Benchtop test rig or `HOST-CTRL` emulator logging `32-byte` telemetry frames, `nFAULT_LEVEL` state transitions, and binary float/optical high-level switch signals with millisecond timestamps.

### 1.2 Required Test Equipment & Fault Injectors
* **Mixed-Signal Oscilloscope & Logic Analyzer:** $\ge 100\text{ MHz}$ bandwidth, $\ge 4$ analog channels + $\ge 8$ digital channels to capture `Trig` (`GPIO 5`), `Echo` input (`5 V` side) and `Echo` output (`3.3 V` MCU pin), `nFAULT_LEVEL`, and UART TX/RX frames.
* **Acoustic Target & Reservoir Rig:** Calibration test vessel or target plate mounted on a linear stage ($2.0\text{ cm}$ to $100.0\text{ cm}$ range with $\pm 0.5\text{ mm}$ reference scale), plus a simulated liquid reservoir with a binary float/optical high-level switch and acoustic foam/ripple generator.
* **Signal / Pulse & Fault Injector:** Programmable pulse/function generator (capable of injecting $100\text{ kHz}$ square waves, open/short fault switches on `Echo` and $\text{I}^2\text{C}$ SDA/SCL, and simulated $5.25\text{ V}$ sensor supply).
* **Serial / Packet & Security Test Harness:** Scripted UART frame injector/sniffer to send malformed frames, replayed packets, and tampered byte sequences, plus a JTAG/SWD probe and CI build runner (for SHA-256 reproducibility and CycloneDX/SPDX SBOM checks).

### 1.3 General Pass/Fail & Deviation Rules
* Every test case (`TC-xxx`) must record **Test ID**, **HUT Serial/Build ID**, **Software/Model Version**, **Date/Operator**, **Raw Evidence Artifact IDs**, and **Pass/Fail Status**.
* Any deviation from quantitative acceptance criteria requires an anomaly report and root-cause disposition before closing V&V.

---

## 2. Functional Verification Protocols (`TC-FUNC`)

### `TC-FUNC-001` — Non-Blocking Ultrasonic Trigger & RMT Capture Timing
* **Objective:** Verify $10\ \mu\text{s}$ trigger pulse width, $5\text{ Hz}$ ($\Delta t = 200\text{ ms}$) measurement cadence, $30\text{ ms}$ hardware timeout, and non-blocking CPU execution (`REQ-FUNC-001`, `DDD §3.1`, `HAZ-002`).
* **Preconditions:** `HUT-ENG` powered with acoustic target placed at $25.0\text{ cm}$; oscilloscope probes attached to `Trig` and `Echo` (`3.3 V` side); telemetry logger active.
* **Execution Procedure:**
  1. Start `LEVEL-MCU` in `MEASURE_NORMAL` state and capture $50$ consecutive trigger/echo cycles on the oscilloscope.
  2. Move the target so no echo returns within $30\text{ ms}$ (or mask acoustic return) for $20$ cycles to observe hardware RMT timeout behavior.
  3. Inspect `tsk_ping_acq` CPU blocking duration during flight time using firmware trace/timestamp markers.
* **Acceptance Criteria:**
  * Trigger pulse width is $10\ \mu\text{s} \pm 1\ \mu\text{s}$.
  * Trigger interval is $200\text{ ms} \pm 5\text{ ms}$ ($5\text{ Hz}$).
  * RMT capture terminates timeout within $30\text{ ms} \pm 0.5\text{ ms}$ with `tsk_ping_acq` CPU blocking $\le 0.5\text{ ms}$ during flight time.
* **Evidence to Capture:** Oscilloscope waveform captures (normal echo & $30\text{ ms}$ timeout) and timing log.

### `TC-FUNC-002` — Explicit Timeout & Blind-Zone Discrimination (No False `0.0 cm`)
* **Objective:** Verify timeout (`duration == 0` / $> 30\text{ ms}$), near-field blind zone ($< 25\text{ mm}$), and out-of-range ($> D_{\max}$) pings are flagged invalid and never emit `0.0 cm` valid level readings (`REQ-FUNC-002`, `REQ-RISK-003`, `HAZ-002`, `HAZ-006`).
* **Preconditions:** `HUT-ENG` in `MEASURE_NORMAL` with $D_{\max}$ configured (e.g., $600\text{ mm}$); UART frame capture enabled on `HOST-SIM`.
* **Execution Procedure:**
  1. Open/disconnect the `Echo` signal line for $10$ ping cycles and record transmitted frames.
  2. Place a reflective target inside the near-field blind zone at $10\text{ mm}$ ($1.0\text{ cm}$) for $10$ ping cycles.
  3. Aim transducer upward/out-of-range ($> D_{\max}$) for $10$ ping cycles.
* **Acceptance Criteria:**
  * $100\%$ of affected pings set invalid/timeout/out-of-range flags (`VALID` bit $= 0$) and report `filtered_distance_mm = 0xFFFF` when window invalid.
  * Zero telemetry frames report a valid $0.0\text{ cm}$ (`0 mm`) distance during timeout or blind-zone conditions.
* **Evidence to Capture:** Captured `32-byte` UART telemetry hex/decoded log across all three fault conditions.

### `TC-FUNC-003` — 5-Ping Median Filtering & Temperature Compensation Accuracy
* **Objective:** Verify 5-ping median filter spike rejection and speed-of-sound temperature compensation $c(T) = 331.3 + 0.606 \cdot T_{\text{amb}}$ (`REQ-FUNC-003`, `DDD §3.3`, `HAZ-001`, `HAZ-005`).
* **Preconditions:** Calibrated reference target positioned at $100.0\text{ mm}$, $250.0\text{ mm}$, and $450.0\text{ mm}$ ($\pm 0.5\text{ mm}$ reference); simulated ambient temperature injected via `HOST-SIM` at $15.0^\circ\text{C}$, $22.0^\circ\text{C}$, and $35.0^\circ\text{C}$.
* **Execution Procedure:**
  1. At each target distance and temperature setpoint, allow the 5-ping median filter to stabilize and log `filtered_distance_mm`.
  2. Inject $1$ spurious/outlier echo pulse width per 5-ping window (simulating a brief surface ripple/foam spike) and observe `filtered_distance_mm`.
  3. Stop sending `HOST-SIM` temperature updates for $> 60\text{ s}$ and verify `TEMP_FALLBACK` status bit behavior.
* **Acceptance Criteria:**
  * Steady-state distance error is within $\pm 3.0\text{ mm}$ across $50\text{–}500\text{ mm}$ and $15^\circ\text{C}\text{–}35^\circ\text{C}$.
  * Single outlier ping in every 5-ping window does not shift `filtered_distance_mm` by more than $\pm 1.0\text{ mm}$.
  * After $> 60\text{ s}$ without temperature updates, `TEMP_FALLBACK` bit is set and nominal $22.0^\circ\text{C}$ fallback is applied.
* **Evidence to Capture:** Reference-vs-measured distance table and telemetry frame log.

### `TC-FUNC-004` — $1\text{ Hz}$ Telemetry Frame Cadence & Schema Conformance
* **Objective:** Verify `tsk_host_comm` emits valid `32-byte` telemetry frames at $1,000\text{ ms} \pm 20\text{ ms}$ (`REQ-FUNC-004`, `DDD §3.4`, `HAZ-007`).
* **Preconditions:** `HUT-ENG` connected to `HOST-SIM` with timestamped UART capture.
* **Execution Procedure:**
  1. Run continuous operation for $1,000$ telemetry frames ($\approx 1,000\text{ s}$ or accelerated bench capture).
  2. Compute inter-frame arrival intervals ($\Delta t_{\text{frame}}$), verify monotonic `frame_seq_id` increment by $+1$, and validate all byte fields.
* **Acceptance Criteria:**
  * $100\%$ of frames are $32\text{ bytes}$ with valid sync (`0xAA55`), monotonic `frame_seq_id`, and inter-frame period within $1,000\text{ ms} \pm 20\text{ ms}$.
* **Evidence to Capture:** Frame timing distribution summary and raw packet log.

### `TC-FUNC-005` — Graceful Degradation on Optional OLED Peripheral Failure
* **Objective:** Verify a missing, NACKing, or shorted $\text{I}^2\text{C}$ OLED display sets `DISPLAY_FAULT` without halting ultrasonic sensing or $1\text{ Hz}$ host telemetry (`REQ-FUNC-005`, `DDD §3.2`, `HAZ-004`).
* **Preconditions:** `HUT-ENG` with optional SSD1306 OLED connected via $\text{I}^2\text{C}$.
* **Execution Procedure:**
  1. Power on `HUT-ENG` with OLED $\text{I}^2\text{C}$ SDA line disconnected (simulated NACK/timeout) and observe startup and telemetry output.
  2. Reconnect OLED, enter `MEASURE_NORMAL`, then force an $\text{I}^2\text{C}$ bus fault during runtime.
* **Acceptance Criteria:**
  * Firmware does not enter an infinite `for(;;)` halt loop; `DISPLAY_FAULT` bit is set in `status_flags`, and `5 Hz` pings plus `1 Hz` `HOST-SIM` telemetry continue uninterrupted.
* **Evidence to Capture:** UART telemetry log showing `DISPLAY_FAULT` assertion and continuous `frame_seq_id` progression.

---

## 3. Non-Functional Verification Protocols (`TC-NF`)

### `TC-NF-001` — $5\text{ V}\rightarrow 3.3\text{ V}$ Level Shifter Voltage Bounding
* **Objective:** Verify `Echo` input to `LEVEL-MCU` `GPIO 18` stays within $\le 3.35\text{ V}$ when `US-SENSOR` operates at up to $5.25\text{ V}$ (`REQ-NF-001`, `REQ-RISK-001`, `DDD §2.2`, `HAZ-003`).
* **Preconditions:** `HUT-ENG` supplied with $5.25\text{ V}$ on `US-SENSOR` VCC and $3.30\text{ V}$ on `LEVEL-MCU` VDD; oscilloscope channels on `US-SENSOR Echo` (A-side) and `MCU GPIO 18` (B-side).
* **Execution Procedure:**
  1. Trigger ultrasonic pings and capture rising/falling edges on both sides of `U2` (`74LVC1T45` + damping/TVS stage) across bench operating temperature ($10^\circ\text{C}$ to $45^\circ\text{C}$ in thermal chamber or controlled bench setup).
  2. Measure peak overshoot and steady-state high voltage on `GPIO 18`.
* **Acceptance Criteria:**
  * Peak voltage on `GPIO 18` never exceeds $3.35\text{ V}$ (well within ESP32-S3 $3.3\text{ V} + 0.3\text{ V}$ absolute maximum rating) and logic low stays $\le 0.4\text{ V}$.
* **Evidence to Capture:** Oscilloscope peak-voltage plots at A-side and B-side.

### `TC-NF-002` — 72-Hour Continuous Endurance, Memory Budget & Zero Steady-State Heap Allocation
* **Objective:** Verify zero dynamic heap allocations after initialization, SRAM usage $\le 70\%$, and stack margins $\ge 256\text{ bytes}$ across a $72\text{-hour}$ run (`REQ-NF-002`, `REQ-NF-003`, `DDD §3.2`, `R-06`).
* **Preconditions:** `HUT-ENG` instrumented with heap allocation hook counters and task stack high-water mark reporting; linker `.map` file available.
* **Execution Procedure:**
  1. Record static SRAM footprint from `.map` file and reset post-init heap allocation/free counters once `INIT_POST` completes.
  2. Run `LEVEL-MCU` continuously for $72\text{ hours}$ at $5\text{ Hz}$ ping rate and $1\text{ Hz}$ telemetry output.
  3. At $72\text{ hours}$, read heap allocation delta, total SRAM high-water mark, and minimum free stack per task.
* **Acceptance Criteria:**
  * Post-init heap allocation count $= 0$ and free count $= 0$.
  * Total SRAM high-water usage $\le 70\%$ of available internal SRAM.
  * Every FreeRTOS task retains $\ge 256\text{ bytes}$ free stack margin with zero stack overflows or resets.
* **Evidence to Capture:** Linker `.map` summary, allocator hook log, and $72\text{-hour}$ task stack watermark report.

### `TC-NF-003` — Hardware Watchdog Recovery on Task Stall
* **Objective:** Verify hardware watchdog resets the MCU and asserts fault recovery within $\le 500\text{ ms}$ when a task stalls (`REQ-NF-003`, `DDD §3.2`, `HAZ-002`).
* **Preconditions:** `HUT-ENG` in `MEASURE_NORMAL` with hardware watchdog enabled ($500\text{ ms}$ timeout) and `nFAULT_LEVEL` monitored by `HOST-SIM`.
* **Execution Procedure:**
  1. Inject a simulated infinite spin/hang inside `tsk_ping_acq` (suppressing its liveness heartbeat).
  2. Measure time from task stall injection to hardware watchdog reset and `nFAULT_LEVEL` / reset-reason audit log entry.
* **Acceptance Criteria:**
  * Watchdog triggers reset within $\le 500\text{ ms}$, `nFAULT_LEVEL` asserts during reset/fault recovery, and audit log records a `WDT_RESET` event upon restart.
* **Evidence to Capture:** Oscilloscope/logic analyzer timing trace of task hang to watchdog reset and NVS audit log dump.

### `TC-NF-004` — Reproducible Build & SBOM Generation Check
* **Objective:** Verify deterministic binary SHA-256 build reproducibility and complete CycloneDX/SPDX SBOM generation (`REQ-NF-004`, `DDD §3.4`, `TM-007`).
* **Preconditions:** Clean CI workspace checked out at a tagged release commit with pinned SDK/library versions.
* **Execution Procedure:**
  1. Execute two independent clean builds of the release firmware image and compare SHA-256 hashes.
  2. Run the automated SBOM generator and inspect that all direct/transitive SOUP libraries, versions, and licenses are listed.
* **Acceptance Criteria:**
  * Build #1 and Build #2 produce identical firmware SHA-256 hashes.
  * SBOM artifact is generated without errors and lists every SOUP component and version in the build manifest.
* **Evidence to Capture:** CI build logs, SHA-256 checksums, and exported SBOM file.

---

## 4. Cybersecurity Verification Protocols (`TC-SEC` — FDA 524B / IEC 81001-5-1)

### `TC-SEC-001` — Authenticated Telemetry & Replay/Tamper Rejection
* **Objective:** Verify `LEVEL-MCU` / `HOST-SIM` authentication checks reject modified or replayed `32-byte` frames (`REQ-SEC-001`, `DDD §3.4`, `TM-001`, `TM-009`).
* **Preconditions:** `HUT-PROD` provisioned with device HMAC key and active with `HOST-SIM`.
* **Execution Procedure:**
  1. Capture a valid `32-byte` telemetry frame (`frame_seq_id = K`), flip $1\text{ bit}$ in `fill_percent_x10` or `hmac_tag`, and inject the altered frame onto the UART line.
  2. Replay a previously valid frame with an older or duplicate `frame_seq_id` (`<= K`).
* **Acceptance Criteria:**
  * $100\%$ of tampered and replayed frames are rejected (not accepted as valid level updates) and increment the security/integrity fault counter in the audit log.
* **Evidence to Capture:** Packet-injection test script log and audit log entries showing rejected frame events.

### `TC-SEC-002` — Secure Boot v2 & Flash Encryption Enforcement
* **Objective:** Verify `HUT-PROD` rejects unsigned/modified firmware images (`REQ-SEC-002`, `DDD §2.3`, `TM-002`).
* **Preconditions:** `HUT-PROD` unit with Secure Boot v2 and Flash Encryption enabled.
* **Execution Procedure:**
  1. Attempt to flash or boot an unsigned or $1\text{-bit}$-corrupted firmware image onto a test partition/unit.
  2. Observe boot console/status and `nFAULT_LEVEL` state.
* **Acceptance Criteria:**
  * Bootloader rejects the invalid image prior to application execution, prevents normal operation, and records a boot verification failure event.
* **Evidence to Capture:** Boot output/fault log demonstrating signature verification rejection.

### `TC-SEC-003` — Production Debug & ROM Bootloader Lockout
* **Objective:** Verify JTAG and UART ROM download mode are disabled on `HUT-PROD` (`REQ-SEC-003`, `DDD §2.2`, `TM-003`, `TM-006`).
* **Preconditions:** `HUT-PROD` unit with production eFuses programmed.
* **Execution Procedure:**
  1. Attempt to attach a JTAG/USB-JTAG debugger and halt/read memory on `HUT-PROD`.
  2. Assert ROM bootloader strapping conditions and attempt serial flash download commands.
  3. Inspect operational UART output for absence of verbose debug/secret strings.
* **Acceptance Criteria:**
  * JTAG debug attach and ROM serial download are blocked/rejected on `HUT-PROD`.
  * Operational UART emits only structured binary frames with zero hardcoded credentials or debug dumps.
* **Evidence to Capture:** Debugger/esptool rejection output and UART capture log.

### `TC-SEC-004` — Capture Edge-Rate Limiting & Malformed UART Input Resilience
* **Objective:** Verify resilience against high-frequency `Echo` EMI/noise bursts and malformed/oversized UART frames (`REQ-SEC-004`, `DDD §3.1`, `TM-004`, `TM-005`).
* **Preconditions:** `HUT-ENG` in `MEASURE_NORMAL` with `HOST-SIM` monitoring telemetry cadence.
* **Execution Procedure:**
  1. Inject a $100\text{ kHz}$ square wave onto `Echo` for $10\text{ seconds}$ while observing CPU load and telemetry cadence.
  2. Send $500$ malformed, truncated, oversized ($> 256\text{ bytes}$), and burst-rate frames into `LEVEL-MCU` UART RX.
* **Acceptance Criteria:**
  * No buffer overflow, crash, or watchdog reset occurs; `1 Hz` telemetry frames continue within $1,000\text{ ms} \pm 20\text{ ms}$.
* **Evidence to Capture:** Burst injection log, telemetry timing log, and MCU health status.

### `TC-SEC-005` — Monotonic Fault & Security Audit Log Verification
* **Objective:** Verify security and fault events are recorded with monotonic sequence IDs and timestamps (`REQ-SEC-005`, `DDD §3.4`, `TM-008`).
* **Preconditions:** `HUT-ENG` / `HUT-PROD` with empty or known baseline audit ring buffer.
* **Execution Procedure:**
  1. Trigger distinct events in sequence: (a) `DISPLAY_FAULT`, (b) `PING_TIMEOUT` fault latch, (c) invalid/tampered frame rejection, and (d) `WDT_RESET`.
  2. Read back the 64-entry audit log and verify ordering, sequence numbers, and timestamps.
* **Acceptance Criteria:**
  * All triggered events appear in chronological order with strictly non-decreasing sequence numbers and valid timestamps.
* **Evidence to Capture:** Exported audit ring-buffer log table.

---

## 5. Risk-Mitigation Verification Protocols (`TC-RISK` — Unacceptable Risk Controls)

### `TC-RISK-001` — Level-Shifter Overvoltage Protection Under Fault Conditions (`HAZ-003` / `R-01`)
* **Objective:** Confirm `5 V` `Echo` signals never overdrive `3.3 V` MCU `GPIO 18` (`REQ-RISK-001`, `REQ-NF-001`).
* **Preconditions:** Same electrical bench setup as `TC-NF-001` with `5.25 V` `Echo` signal active.
* **Execution Procedure:**
  1. Capture `Echo` A-side ($5.25\text{ V}$) and B-side (`GPIO 18`) waveforms across rising/falling transitions and sustained high states.
* **Acceptance Criteria:**
  * `GPIO 18` peak voltage $\le 3.35\text{ V}$ across all test cycles.
* **Evidence to Capture:** Oscilloscope overlay screenshot of `Echo_5V` and `Echo_3V3`.

### `TC-RISK-002` — Independent Binary High-Level Switch Segregation (`HAZ-001`, `HAZ-004`, `HAZ-008` / `R-04`)
* **Objective:** Verify `HOST-CTRL` / `HOST-SIM` enforces overflow protection via an independent binary float/optical switch even if ultrasonic level telemetry reports a false low/partial fill (`REQ-RISK-002`, `DDD §1.2`).
* **Preconditions:** `HOST-SIM` monitoring both `LEVEL-MCU` telemetry and a simulated binary float/optical high-level switch input.
* **Execution Procedure:**
  1. Configure `LEVEL-MCU` telemetry to report a normal `45.0%` fill level.
  2. Assert the independent binary high-level switch signal to `HOST-SIM` (simulating a full waste carboy despite an acoustic foam/multipath reading).
* **Acceptance Criteria:**
  * `HOST-SIM` / `HOST-CTRL` immediately triggers the high-level overflow interlock/stop condition independent of the `45.0%` ultrasonic reading.
* **Evidence to Capture:** Timestamped event log showing binary switch assertion and immediate interlock response.

### `TC-RISK-003` — $\ge 3.5\text{ cm}$ Mechanical Standoff & 3-Ping Fault Latching (`HAZ-002`, `HAZ-006` / `R-02`, `R-03`)
* **Objective:** Verify mechanical standoff clearance ($\ge 3.5\text{ cm}$ above maximum fluid level) and `SENSOR_FAULT` + `nFAULT_LEVEL` assertion after $\ge 3$ consecutive failed pings within $1.0\text{ s}$ (`REQ-RISK-003`, `DDD §2.2`, `DDD §3.5`).
* **Preconditions:** Reservoir/test rig assembled with transducer standoff; `HOST-SIM` monitoring `nFAULT_LEVEL` and telemetry frames.
* **Execution Procedure:**
  1. Measure physical distance from transducer face to maximum fluid line on mechanical assembly/drawing (`[Inspection]`).
  2. Block or disconnect echo returns for $3$ consecutive $200\text{ ms}$ ping cycles ($600\text{ ms}$) and measure time to `SENSOR_FAULT` flag and `nFAULT_LEVEL` assertion.
  3. Restore valid echo returns for $5$ consecutive cycles and verify recovery behavior.
* **Acceptance Criteria:**
  * Mechanical standoff is $\ge 35.0\text{ mm}$ ($3.5\text{ cm}$).
  * Within $\le 1,000\text{ ms}$ ($1.0\text{ s}$) of $3$ consecutive failed pings, `SENSOR_FAULT` is set and `nFAULT_LEVEL` asserts low; normal state resumes only after $5$ consecutive valid pings.
* **Evidence to Capture:** Mechanical measurement record, logic analyzer trace of `nFAULT_LEVEL`, and telemetry log.

### `TC-RISK-004` — $3,000\text{ ms}$ Stale-Frame Detection on Host Interface (`HAZ-007` / `TM-004`)
* **Objective:** Verify `HOST-SIM` / `HOST-CTRL` detects missing or stale `LEVEL-MCU` telemetry within $\le 3,000\text{ ms}$ (`REQ-RISK-004`, `DDD §3.5`).
* **Preconditions:** Active telemetry stream between `LEVEL-MCU` and `HOST-SIM`.
* **Execution Procedure:**
  1. Disconnect the UART TX line or halt `LEVEL-MCU` telemetry transmission at $t = 0\text{ ms}$.
  2. Measure elapsed time until `HOST-SIM` transitions sidecar level status to `STALE/UNAVAILABLE`.
* **Acceptance Criteria:**
  * `HOST-SIM` marks sidecar level telemetry as `STALE/UNAVAILABLE` at or before $3,000\text{ ms}$ from the last valid frame.
* **Evidence to Capture:** `HOST-SIM` timestamp log showing last valid frame and `STALE/UNAVAILABLE` transition time.

---

## 6. End-to-End V&V Traceability Matrix

| Linked Hazard / Threat | Requirement ID | Design Element (`DDD`) | Verification Protocol (`TC`) | Method |
| :--- | :--- | :--- | :--- | :--- |
| `HAZ-002` / `R-02` | `REQ-FUNC-001` | RMT CH0 TX + CH1 RX ($30\text{ ms}$ WDT) | `TC-FUNC-001` | `[Test]` |
| `HAZ-002`, `HAZ-006` / `R-03` | `REQ-FUNC-002` | `duration == 0`, `< 25 mm`, `> D_max` gate | `TC-FUNC-002` | `[Test]` |
| `HAZ-001`, `HAZ-005` / `R-04` | `REQ-FUNC-003` | 5-ping median filter + $c(T)$ formula | `TC-FUNC-003` | `[Test]` |
| `HAZ-007` | `REQ-FUNC-004` | `tsk_host_comm` $1\text{ Hz}$ `32-byte` frame | `TC-FUNC-004` | `[Test]` |
| `HAZ-004` / `R-05` | `REQ-FUNC-005` | `tsk_oled_diag` $20\text{ ms}$ timeout + `DISPLAY_FAULT` | `TC-FUNC-005` | `[Test]` |
| `HAZ-003` / `R-01` | `REQ-NF-001` | `74LVC1T45` $5\text{ V}\rightarrow 3.3\text{ V}$ + TVS | `TC-NF-001` | `[Analysis]`, `[Test]` |
| `R-06` | `REQ-NF-002` | Static RTOS/buffer allocation + stack margin | `TC-NF-002` | `[Analysis]`, `[Test]` |
| `HAZ-002` / `R-02` | `REQ-NF-003` | `tsk_wdt_sup` + $500\text{ ms}$ hardware WDT | `TC-NF-003` | `[Test]` |
| `TM-007` / `R-06` | `REQ-NF-004` | Pinned versions + CI CycloneDX SBOM | `TC-NF-004` | `[Inspection]`, `[Test]` |
| `TM-001`, `TM-009` | `REQ-SEC-001` | Monotonic `frame_seq_id` + `HMAC-SHA256` | `TC-SEC-001` | `[Test]` |
| `TM-002` | `REQ-SEC-002` | Secure Boot v2 + Flash Encryption | `TC-SEC-002` | `[Test]` |
| `TM-003`, `TM-006` | `REQ-SEC-003` | Production eFuse lock + binary protocol | `TC-SEC-003` | `[Inspection]`, `[Test]` |
| `TM-004`, `TM-005` | `REQ-SEC-004` | RMT $50\ \mu\text{s}$ glitch filter + bounded parser | `TC-SEC-004` | `[Test]` |
| `TM-008` | `REQ-SEC-005` | 64-entry NVS monotonic audit ring buffer | `TC-SEC-005` | `[Demonstration]`, `[Test]` |
| `HAZ-003` / `R-01` | `REQ-RISK-001` | `U2` level-translation stage ($\le 3.35\text{ V}$) | `TC-RISK-001` | `[Inspection]`, `[Test]` |
| `HAZ-001`, `HAZ-004`, `HAZ-008` | `REQ-RISK-002` | Independent float/optical high-level switch | `TC-RISK-002` | `[Analysis]`, `[Test]` |
| `HAZ-002`, `HAZ-006` | `REQ-RISK-003` | $\ge 3.5\text{ cm}$ standoff + 3-ping latch + `nFAULT_LEVEL` | `TC-RISK-003` | `[Inspection]`, `[Test]` |
| `HAZ-007` / `TM-004` | `REQ-RISK-004` | `HOST-CTRL` $3,000\text{ ms}$ stale-frame timeout | `TC-RISK-004` | `[Test]` |