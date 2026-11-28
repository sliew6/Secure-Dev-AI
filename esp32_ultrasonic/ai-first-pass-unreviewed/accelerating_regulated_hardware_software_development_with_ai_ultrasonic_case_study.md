# Accelerating Regulated Hardware & Software Development with AI: A Practical Walkthrough Using an Ultrasonic Level Sensor

**By:** Siau-Way Liew, MSEE, MBA — Regulated Embedded & IVD Systems Architect

**Target Audience:** MedTech / IVD Engineering Leaders, Quality & Regulatory Professionals, Principal Embedded Architects

**Reference Example:** Hardening an ESP32 + HC-SR04 Ultrasonic Ranging Setup into an Advisory Reagent/Waste Level Sidecar for an In Vitro Diagnostic (IVD) Analyzer

**Companion Guide:** *Hands-On ESP32 + HC-SR04 Walkthrough & Prompt Templates* (`[INSERT LINK TO COMPANION TUTORIAL]`)

> **Scope & Experimental Baseline Note:**
> 1. **Illustrative Example Only:** *This example is used strictly to illustrate an AI-assisted design control and documentation workflow. It is not a recommendation or practical reference design for an actual IVD fluidics subsystem.*
> 2. **Unreviewed First-Pass Baseline:** *The artifacts produced in the companion tutorial represent raw, unreviewed first-pass AI outputs chained without manual intervention between stages. In follow-on articles in this series, we will audit, red-team, and update those exact baseline drafts step by step to demonstrate in detail why human engineering judgment is essential to produce accurate, compliant results.*

> **How to Read This Series:** This overview walks through the **end-to-end engineering methodology, trade-offs, and human review gates** used to take a bench sensor prototype toward regulated documentation. If you want the **step-by-step circuit/code teardown, exact copy-paste prompts, and unreviewed baseline outputs** from the initial prompt chain, jump into the companion tutorial (`[INSERT LINK TO COMPANION TUTORIAL]`)—either alongside this article or right after finishing it.

## Introduction: Speed Without Cutting Corners

In regulated medical device and IVD work, bottlenecks rarely come from slow typing. They happen when risk analysis, requirements, design specs, and verification tests drift out of sync—or when a team tries to stretch a bench prototype into something defensible under **ISO 14971**, **IEC 62304**, **FDA QMSR / ISO 13485**, and (where applicable) **FDA Section 524B / IEC 81001-5-1**.

LLMs can help cut down the blank-page slog of drafting structured specs and spotting edge cases, but they also produce convincing-looking compliance prose that misses physical failure modes or invents requirements you can't actually test. To see where AI helps and where it gets in the way, this article traces a concrete running example—adapting a standard **ESP32 + HC-SR04 ultrasonic sensor** setup into an advisory non-contact liquid/waste level monitor on an IVD fluidics subsystem—across a disciplined five-stage documentation and verification workflow.

## 1. Starting From a Real Reference, Not a Blank Page

Asking an AI to *"design a medical ultrasonic level sensor"* almost always gives you a generic checklist. As an example, starting from a concrete reference use case—like a typical ESP32 + HC-SR04 Arduino sketch—gives you real pins, timing assumptions, and code behavior to pick apart.

A basic HC-SR04 setup is deceptively simple: send a $10\ \mu\text{s}$ trigger pulse, measure the echo pulse width (often with a blocking `pulseIn()` call), convert time-of-flight to distance using a fixed speed of sound like $0.034\text{ cm}/\mu\text{s}$, and print the reading.

Treat that same circuit as an auxiliary level check on a reagent bottle or waste carboy, and the real engineering questions show up right away: where does this sit relative to primary fluidics control and overflow protection, what happens when a $5\text{ V}$ echo hits a $3.3\text{ V}$ GPIO pin without proper level shifting, and how does the firmware behave when liquid foam scatters the acoustic return or a peripheral hangs? *(In the companion tutorial, we capture the AI's raw, unreviewed first-pass teardown of this baseline circuit and sketch before running the rest of the prompt chain.)*

## 2. The Prompting Process: Chaining Context Instead of One-Shot Prompts

Asking an LLM to spit out a full requirements, design, and test package in one prompt usually produces tangled assumptions—the model guesses design details before risk controls are settled, or invents requirements that don't map cleanly to a test. Chaining prompts stage by stage keeps the inputs bounded so each artifact has a clear job:

1. **Case Study & Risk Framing:** Pin down what the reference code and circuit actually do, where the system boundary sits in a device setup, what works as-is, and where safety or security gaps show up.

2. **Structured Risk & Threat Modeling:** Translate those gaps into an **ISO 14971** two-stage probability/severity hazard analysis ($P_1$, $P_2$, Severity, risk acceptability, and risk controls) alongside a **STRIDE + CVSS v3.1** cybersecurity threat model tied to **FDA Section 524B** and **IEC 81001-5-1**.

3. **System Requirements Specification (SyRD):** Convert unacceptable risks and system needs into verifiable `SHALL` statements with explicit verification methods (`[Test]`, `[Analysis]`, `[Inspection]`, `[Demonstration]`).

4. **Detailed Design Description (DDD):** Map every requirement to specific hardware circuits, mechanical constraints, RTOS task/memory structures, signal-processing math, security controls, and state machines.

5. **Verification Protocols (V&V):** Define pass/fail criteria, instrumentation, fault-injection steps, and evidence to capture for every requirement.

### Why Chaining Matters

When you lock in design and traceability IDs early—such as `HAZ-001`, `TM-001`, `REQ-xxx`, and `DDD-xxx`—the AI can maintain **bidirectional traceability** across documents. That eliminates hours of manual cross-referencing while keeping every generated statement anchored to a specific risk or requirement—though as our unreviewed baseline run demonstrates, unverified assumptions also propagate downstream if an engineer does not inspect and correct each stage.

## 3. Human Review: Where Domain Judgment Is Non-Negotiable

AI accelerates structure, drafting speed, and breadth of edge-case brainstorming—but **human engineering judgment owns truth, safety, and accountability**. In our companion tutorial, we deliberately leave the first-pass outputs unedited so you can see raw AI behavior; in the follow-on review articles, we walk through how an engineer audits and updates every stage.

During human review of the HC-SR04 ultrasonic example, several critical checks must be enforced or sharpened:

* **Architectural Segregation First:** A continuous ultrasonic sensor is great for advisory fill-level tracking and early operator warnings, *not* as the sole hard-stop against a biohazard waste spill if acoustic foam or condensation masks the surface. Human review enforces keeping the sidecar advisory and pairing critical overflow protection with an independent deterministic switch on the main controller.

* **Electrical & Physical Reality:** A $5\text{ V}$ echo signal wired straight into a $3.3\text{ V}$ MCU pin is a classic bench shortcut that creates long-term overstress risk. Similarly, a `pulseIn()` timeout returning `0` can turn a lost echo into a misleading `0.0 cm` reading if not explicitly trapped. Human review insists on level-shifting hardware, dead-zone standoff geometry, and explicit fault states.

* **Verifiability of Every `SHALL`:** Vague requirements like *"The system shall be fast and reliable"* cannot pass verification. Human review pushes every requirement toward measurable bounds (such as sampling cadence, timeout windows, memory/stack margins, and explicit fault-injection pass/fail thresholds) and reconciles subtle numeric mismatches—such as aligning near-field blind-zone limits with mechanical standoff clearances.

* **Constructive, IP-Safe Framing:** When analyzing public code or tutorials, human review ensures the critique stays focused on **suitability for regulated environments and constructive hardening**, with proper attribution and without reproducing large chunks of third-party source code.

## 4. Refinement Cycles: Tightening the Loop Between Risk, Design, and Test

The real leverage of AI in regulated development shows up during **refinement cycles**. Instead of treating a first-pass AI chain as final, you iterate across specific weak spots—which is exactly what we will demonstrate in detail in the upcoming review articles:

* **Cycle 1 — Risk to Requirement Alignment:** When a high/unacceptable risk appears in the hazard or threat table, verify that a corresponding `REQ-RISK-xxx` requirement exists—and that it isn't left as wishful thinking or inflated with unnecessary complexity.

* **Cycle 2 — Requirement to Design Feasibility:** Check whether a requirement can actually be met cleanly in hardware and firmware. For instance, replacing blocking `pulseIn()` and `delay()` calls with a hardware capture peripheral (like ESP32 RMT/MCPWM with a hardware timeout), static memory allocation, and bounded task priorities directly resolves timing and heap-fragmentation risks.

* **Cycle 3 — Design to Testability:** Every design feature should map cleanly to a test case (`TC-xxx`) that can actually be executed on a bench with an oscilloscope, fault injector, or packet/signal test harness. If a requirement is hard to test, refine the requirement or add a test hook/observable status flag in the design.

Each pass takes minutes rather than days because the AI can propagate agreed changes across tables, requirements, design sections, and test protocols consistently—while you verify the engineering logic at every step.

## 5. Finalizing Implementation & Generating Final Documentation

Once the requirements, design, and verification protocols align, implementation and documentation move forward together rather than as an afterthought:

1. **Implement Against the Design & Traceability IDs:** Build the hardware protection/isolation stage, mechanical mounting checks, and deterministic firmware state machine in alignment with the DDD, tagging modules and tests to their requirement and risk IDs.

2. **Execute V&V and Capture Objective Evidence:** Run functional, non-functional, cybersecurity, and risk-mitigation test protocols—capturing oscilloscope traces, fault-injection logs, stack/heap watermarks, build hashes, and SBOM artifacts.

3. **Assemble & Lock Controlled Documentation:** Produce clean, versioned release artifacts (SyRD, DDD, Risk/Threat registers, and V&V protocols/results) ready for design review, quality management system (QMS) filing, or technical due diligence.

Crucially, **AI does not replace formal V&V execution or regulatory sign-off**. Generating a test protocol is not the same as running the test on real hardware and signing off on objective evidence. What AI *does* change is the **front-loaded friction**: engineers spend far less time formatting tables and boilerplate prose, and far more time validating physics, edge cases, safety boundaries, and test results.

## 6. Auditor Reality Check: What This Workflow Does *Not* Replace

Viewing this workflow through the eyes of an **FDA reviewer or EU MDR/IVDR Notified Body auditor** draws a sharp line between **accelerated engineering drafting** and **regulatory conformity**. Drafting structured documents with AI does not automatically satisfy design controls or conformity assessment. An auditor inspecting a technical file built with this process will look closely for what a drafting workflow alone does *not* provide:

* **QMS Governance, Sign-Offs & Provenance (FDA QMSR / ISO 13485):** Auditors evaluate controlled processes, not fluent prose. "Human review" must be backed by documented reviewer competence, formal design/verification approval records, revision history, and provenance/version control over inputs, prompts/configurations, and generated artifacts—plus a formal **IEC 62304 software safety classification** and documentation-level rationale before locking lifecycle rigor.

* **Intended Purpose, Use Environment & Device Qualification (EU MDR / IVDR / FDA):** Before risk scoring or requirements make sense, the intended purpose, clinical/analytical claims, safety/accessory qualification, operating environment, and user profile must be explicitly defined so hazards and foreseeable misuse reflect real conditions rather than generic assumptions.

* **End-to-End ISO 14971 Risk Management & Verification Effectiveness:** A spreadsheet of hazards and mitigation tags is only a starting point. Auditors look for overall residual risk acceptability evaluation, benefit-risk analysis where relevant, objective proof that each risk control actually works without introducing new hazards, and ongoing post-market/production feedback into risk files.

* **Validation vs. Verification & Qualified SOUP/OTS:** Passing a bench test of a requirement is *verification*; proving the sensor performs reliably amid real acoustic foam, vapor/condensation, thermal shifts, container geometry, and electrical noise in its intended setting is *validation*. Likewise, open-source tutorials and third-party libraries are not qualified off-the-shelf/SOUP components by default—they require version control, anomaly/known-issue evaluation, and risk justification.

* **Full Cybersecurity Lifecycle & ML Governance (FDA Section 524B / IEC 81001-5-1 / PCCP):** Threat modeling and CVSS scores must be paired with an accurate Software Bill of Materials (SBOM), vulnerability tracking and patching processes, strict separation between debug/test builds and locked production hardware, and—whenever ML/TinyML is introduced—dataset governance, drift monitoring, and controlled change management (such as a Predetermined Change Control Plan).

In short, this workflow helps engineers **get to a stronger first-pass technical architecture and specification faster**—which makes real engineering review, hardware/software testing, and QMS compliance far smoother, without pretending the shortcut replaces the compliance work.

## Conclusion: A Practical Playbook for Regulated Teams

Using AI like Gemini to accelerate regulated hardware and software development works best when you treat it as a **high-speed drafting and cross-checking partner inside a disciplined engineering workflow**:

* Start from concrete systems and clear safety boundaries.

* Chain focused prompts across Case Study $\rightarrow$ ISO 14971 & CVSS Risk Analysis $\rightarrow$ SyRD $\rightarrow$ DDD $\rightarrow$ V&V Protocols.

* Apply strict human review to physics, safety segregation, security controls, and testability.

* Use short refinement cycles to keep risk, design, and verification tightly coupled through final implementation and documentation.

For teams building medical devices, IVD instruments, or safety-conscious embedded systems, that combination—**structured AI acceleration plus experienced human engineering judgment**—delivers both faster iteration and stronger audit readiness.

**Next Step:** Ready to inspect the exact copy-paste prompt chain and the **unreviewed first-pass baseline outputs** from this run? Continue to the **\[Companion Tutorial: Hands-On ESP32 + HC-SR04 Walkthrough & Prompt Templates\]** (`[INSERT LINK TO COMPANION TUTORIAL]`)—and stay tuned for the follow-on articles where we apply human engineering review and red-teaming to see how each artifact evolves.