# Case Study: Evaluating the ESP32 + HC-SR04 Ultrasonic Sensor Reference for Regulated IVD & Medical Systems

**Target Reference:** Random Nerd Tutorials — *ESP32 with HC-SR04 Ultrasonic Sensor with Arduino IDE* (`https://randomnerdtutorials.com/esp32-hc-sr04-ultrasonic-arduino/`, MIT-style header notice)  
**Hardware / Runtime Analyzed:** ESP32 DevKit (`3.3 V` logic), HC-SR04 Ultrasonic Ranging Module (`5 V` VCC/TTL, `40 kHz`, `Trig` = GPIO 5, `Echo` = GPIO 18), optional SSD1306 $\text{I}^2\text{C}$ OLED (`0x3C`), Arduino Core (`pulseIn()`, blocking `delay(1000)`)  
**Disclaimer:** Independent engineering evaluation of hardware/software suitability and risk controls for regulated contexts; not affiliated with or endorsed by Random Nerd Tutorials, and not formal legal or regulatory advice.

---

## 1. System Overview & Intended Context

* **What the reference implementation does:** Drives an HC-SR04 ultrasonic time-of-flight ranging module from an ESP32 using Arduino GPIO calls. Every $1\text{ second}$, `loop()` emits a $10\ \mu\text{s}$ trigger pulse on `GPIO 5`, calls blocking `pulseIn(echoPin, HIGH)` on `GPIO 18` to measure echo pulse width in microseconds, converts time-of-flight to distance using a fixed speed-of-sound constant ($0.034\text{ cm}/\mu\text{s}$ at $20^\circ\text{C}$), and outputs distance over UART (`115200 baud`) and an optional $\text{I}^2\text{C}$ OLED display.
* **Original design intent:** Introductory hobbyist/educational tutorial illustrating basic sonar distance measurement on an ESP32.
* **Hypothetical regulated deployment:** Evaluated as an **auxiliary non-contact liquid-level monitor** for bulk reagent carboys, wash buffers, or liquid biohazard waste containers inside an automated IVD analyzer—reporting fill-level telemetry to a primary analyzer controller (`HOST-CTRL`).

---

## 2. What Works Well Out of the Box

* **Minimalist, readable control flow:** Clean separation between trigger generation ($2\ \mu\text{s}$ low $\rightarrow$ $10\ \mu\text{s}$ high $\rightarrow$ low), echo capture, and unit conversion makes the baseline timing logic immediately transparent.
* **Non-contact physical measurement principle:** Acoustic ranging avoids direct contact with corrosive reagents or biohazardous waste fluids, reducing carryover and chemical compatibility concerns when mounted above a container.
* **Low pin and compute overhead:** Requires only two digital GPIOs and trivial arithmetic, leaving ample compute headroom if migrated to an interrupt/timer-driven architecture.

---

## 3. Failure Modes & Added Risks in a Regulated Context (ISO 14971 / IEC 62304)

> *Note: References below evaluate the tutorial's schematic and Arduino sketch against regulated IVD/medical hardware and software expectations.*

| ID | Failure Mode / Gap (Reference Artifact) | Potential Hazard / Impact | Why It Matters Under ISO 14971 / IEC 62304 |
| :--- | :--- | :--- | :--- |
| **`R-01`** | **5 V Echo TTL wired directly to 3.3 V ESP32 GPIO** (`Echo` $\rightarrow$ `GPIO 18` without level shifting) | Over-voltage stress ($5\text{ V}$ into non-$5\text{ V}$-tolerant ESP32 pin) causes gradual GPIO degradation or permanent pin latch-up, resulting in missed echo pulses or false level readings. | **ISO 14971 §5.4 / Hardware Reliability:** Operating components outside absolute maximum electrical ratings introduces latent hardware failure modes. |
| **`R-02`** | **Default 1-second blocking `pulseIn()` without bounded timeout** (`duration = pulseIn(echoPin, HIGH)`) | If an echo is lost (angled foam, acoustic absorption, disconnected wire), `pulseIn()` blocks up to its default $1\text{ s}$ timeout, stalling the main loop and causing missed deadlines or watchdog resets. | **IEC 62304 §5.5.3:** Unbounded blocking calls violate deterministic execution and prevent timely fault detection. |
| **`R-03`** | **Zero-duration (`duration == 0`) & dead-zone (`< 2 cm`) misinterpretation** (`distanceCm = duration * 0.034 / 2`) | When `pulseIn()` times out, it returns `0`, which computes `distanceCm = 0.0`—making a **lost echo or disconnected sensor look like a completely full/overflowing tank** (or vice versa depending on mounting). Similarly, fluid rising inside the $2\text{ cm}$ blind zone produces erratic wrap-around readings. | **ISO 14971 / IEC 62304 §5.5:** Failing to distinguish `0` timeout from valid minimum distance creates an unsafe false-state ambiguity. |
| **`R-04`** | **Uncorrected temperature, humidity & acoustic foam/condensation effects** (`#define SOUND_SPEED 0.034`) | Speed of sound shifts $\approx 0.17\%\text{/}^\circ\text{C}$; condensation on transducer faces, surface foam, or narrow carboy walls cause multipath reflections and level drift, risking silent reagent depletion or waste overflow. | **ISO 14971 §6 / Environmental Factors:** Environmental and container geometry sensitivities must be bounded or compensated if used for fluid management. |
| **`R-05`** | **Infinite halt loop on peripheral init failure** (`if(!display.begin(...)) { for(;;); }` in OLED variant) | A disconnected or failed auxiliary OLED display permanently halts firmware execution inside `setup()`, taking down level monitoring completely. | **IEC 62304 §4.3 / Fault Tolerance:** A non-critical display fault must never disable primary sensing or fault reporting. |
| **`R-06`** | **Unverified SOUP & blocking `delay(1000)` scheduling** (Arduino Core, `Adafruit_SSD1306`, `Adafruit_GFX`) | Blocking delays and untracked third-party display/core libraries prevent deterministic concurrency and lack documented SOUP anomaly/memory verification. | **IEC 62304 §8.1.2:** Third-party libraries require version pinning, memory bounds, and isolation from critical sensing loops. |

---

## 4. Cybersecurity Threat Modeling & Mitigations (FDA 524B / IEC 81001-5-1 Lens)

* **Trust Boundaries & Attack Surface:**
  1. **Physical / Sensor Wiring Boundary:** Unshielded jumper/harness lines (`Trig`, `Echo`, `5 V`, `GND`) between the reservoir lid and ESP32 (susceptible to EMI coupling, physical disconnection, or signal injection).
  2. **Host Telemetry & Service Boundary:** Unauthenticated UART (`Serial.begin(115200)`) or added network interface carrying distance/level readings to `HOST-CTRL` or service tools.
  3. **Firmware & Debug Boundary:** Flash memory holding firmware binary, constants, and exposed UART/JTAG programming interfaces.
  4. **Supply Chain / SOUP Boundary:** Arduino ESP32 core and third-party display/peripheral libraries (`Adafruit_SSD1306`, `Adafruit_GFX`).
* **Security-to-Safety Hazard Link:** Spoofing or freezing liquid-level telemetry on a waste carboy or critical wash buffer can mask a full waste container (causing biohazard spill/overflow inside the analyzer) or falsify reagent availability (causing aborted patient runs or incomplete wash cycles).

| Threat / Attack Vector (STRIDE) | Affected Asset / Boundary | Potential Impact (Security & Safety) | Mitigation / Architectural Control | Verification & Traceability Check |
| :--- | :--- | :--- | :--- | :--- |
| **Spoofing & Tampering** (Unauthenticated UART telemetry; unverified firmware flash) | ESP32 $\leftrightarrow$ `HOST-CTRL` serial link & flash binary | Forged or frozen level readings mask waste overflow or reagent depletion; unauthorized threshold edits. | Frame telemetry with monotonic sequence IDs, timestamps, and CRC-32 / HMAC authentication; enable ESP32 Secure Boot v2 + Flash Encryption. | Frame-tampering & replay injection test (`TC-SEC-01`); Secure Boot signature-failure boot test (`TC-SEC-02`). |
| **Information Disclosure & Elevation of Privilege** (Verbose plaintext serial output & open ROM/JTAG debug pins) | UART console & physical debug headers | Exposure of internal instrument state/diagnostics and unauthorized firmware extraction or reflashing. | Replace verbose debug prints with structured binary telemetry; disable JTAG and ROM download mode via production eFuses. | Physical JTAG/UART probe check and binary string inspection on production unit (`TC-SEC-03`). |
| **Denial of Service (DoS)** (Floating/shorted `Echo` pin or bus EMI triggering continuous timeouts/interrupt storms) | `Echo` GPIO ISR / capture peripheral & main loop | Task starvation, missed level updates, or continuous watchdog resets. | Use hardware RMT/MCPWM capture with bounded hardware timeout ($\le 30\text{ ms}$) and ISR edge-rate limiting; supervise with hardware watchdog. | Signal-generator burst/floating-pin fault injection confirming bounded CPU load (`TC-SEC-04`). |
| **Repudiation & Supply-Chain Drift** (Stateless prints without fault history; unpinned Arduino/Adafruit libraries) | Event logs & build/SBOM artifacts | No audit trail of sensor timeouts, overflow warnings, or brownouts; exposure to unpatched SOUP CVEs. | Maintain a sequence-numbered, timestamped fault/event ring log synced to `HOST-CTRL`; pin SDK/library versions and generate CycloneDX/SPDX SBOM per build. | CI SBOM verification check (`TC-SEC-05`) and fault-log persistence test (`TC-SEC-06`). |

* **Residual Risk & Postmarket Notes:** Ultrasonic ranging remains inherently sensitive to thick surface foam, steep container angles, and acoustic noise. Residual risk is controlled by pairing ultrasonic continuous level telemetry with an **independent deterministic float/optical high-level overflow switch** on waste containers, and monitoring field sensor-timeout rates post-market.

---

## 5. Architectural Hardening & Verification Plan

1. **Hardware Electrical & Mechanical Hardening:**
   * Insert a bidirectional voltage-level shifter (or precision resistive divider + clamping protection) on the `5 V` HC-SR04 `Echo` line so `GPIO 18` never exceeds $3.3\text{ V}$ (`R-01`).
   * Mount the transducer with a mechanical standoff keeping maximum liquid height at least $3\text{–}5\text{ cm}$ below the transducer face (outside the $2\text{ cm}$ dead zone) and route twisted/shielded cabling away from pump motors.
2. **Non-Blocking Hardware-Timer / RMT Capture:**
   * Replace blocking `pulseIn()` and `delay(1000)` with the ESP32 **RMT (Remote Control Transceiver)** or **MCPWM capture** peripheral configured with a strict $30\text{ ms}$ hardware timeout ($\approx 5\text{ m}$ max round-trip), freeing the CPU completely during flight time (`R-02`).
3. **Explicit Fault Discrimination & Multi-Sample Filtering:**
   * Explicitly reject `duration == 0` (timeout) and out-of-envelope readings (`< 2.5 cm` or `> container_depth`) as `SENSOR_TIMEOUT` / `OUT_OF_RANGE` rather than computing `0.0 cm` (`R-03`).
   * Apply a 5-sample median filter to reject single-ping acoustic spikes and incorporate ambient temperature compensation ($c(T) \approx 331.3 + 0.606 \cdot T^\circ\text{C}$) if temperature telemetry is available (`R-04`).
4. **Graceful Degradation & Safety Segregation:**
   * Remove `for(;;)` traps on peripheral init (`R-05`); treat local OLED status as optional diagnostic output while reporting primary level and fault flags over isolated, authenticated IPC to `HOST-CTRL`.
   * Keep final waste-overflow shutoff backed by an independent binary float/optical switch (IEC 62304 segregation).

---

## 6. Takeaway

The Random Nerd Tutorials ESP32 + HC-SR04 sketch is a crisp starting point for verifying basic sonar wiring on a bench, but porting it directly into an IVD instrument introduces textbook hardware and firmware traps: **$5\text{ V}$-to-$3.3\text{ V}$ GPIO overstress, blocking `pulseIn()` stalls, `0`-timeout ambiguity masking lost echoes as full tanks, and fatal `for(;;)` display traps**. Hardening it requires level shifting, hardware-timer/RMT capture with explicit timeout states, median/environmental compensation, and independent overflow interlocks.