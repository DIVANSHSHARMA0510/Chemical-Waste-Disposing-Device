# AI-Based Smart Waste Treatment Device (Version 3)
**CircuitDigest IoT & AI Inference Design Challenge 2026**  
**Target Platform:** M5Stack Tab5 (C145)  
**Author:** Divansh Sharma (Solo Entry)

---

> ### Note to Judges & Reviewers
> The documents, charts, and proposals uploaded in this repository are **historical archive files** from the past two years of my work on this project. Some details in those older files (such as school-only focus, earlier cost estimates, or rough illustrative graphs) may differ from my current Version 3 submission. They are included strictly as **proof of long-term development, iteration, and real-world proposals** made to schools—not as exact specifications or empirical claims for the current Version 3 build.

---

## 1. Problem Statement
A few years back during school laboratory demonstrations, I noticed a lot of used chemicals and toxic materials being tossed into normal dustbins or washed down drains without proper disposal systems. When I researched why, I found that typical schools with proper science labs do not treat or dispose of these wastes properly because industrial treatment methods are far too expensive—so a cheaper, practical on-site solution was needed.

Along the way, I also noticed that while I originally built this for schools, local businesses like **automobile workshops and commercial laundries** use chemical products daily and dispose of effluents in a very similar way—often on an even greater scale than schools. Without an affordable, dependable way to classify, treat, and verify safe disposal on-site, harmful chemical waste keeps slipping into everyday drains and surrounding environments.

---

## 2. Project Evolution & Lessons Learned (V1 → V2 → V3)

### Version 1: Manual Eco Disposal Kit (School Pilot)
* **What I Built:** A low-cost, modular manual treatment kit using segregation containers, pH strips/meters, neutralizing reagents, filtration, and adsorption media[cite: 3, 4].
* **Field Testing:** Tested with a neighboring **Kendriya Vidyalaya (KV)** school, where it was formally adopted for lab use.
* **Key Lesson:** A few months later, we observed that manual segregation and step-by-step handling took too much time and effort for busy staff, causing users to slowly revert to old dumping habits.

### Version 2: Automated Treatment Unit (No AI / No IoT)
* **What I Built:** A threshold-driven automated system equipped with sensors, peristaltic dosing pumps, and pre-programmed treatment pathways to remove manual effort[cite: 5].
* **Key Lesson:** Although untested in external schools, extended bench testing exposed critical reliability flaws in raw automation:
  * Premature discharge before neutralization actually completed.
  * Acting blindly on noisy, drifted, or faulty sensor readings.
  * False "treatment complete" status claims without real verification.
  * Weak operational accountability and logging.

### Version 3: Edge-AI Smart Treatment System (Current Challenge Build)
* **What Changes:** Built around the **M5Stack Tab5 (C145)** to bring local edge-AI validation, multi-sensor cross-checking, operator guidance, and verifiable logs to small-scale commercial and lab chemical waste.

---

## 3. Version 3 Architecture on M5Stack Tab5 (C145)

### Hardware & Sensing Layer
* **Core Controller & UI:** M5Stack Tab5 (C145) with integrated 5-inch touchscreen display for step-by-step operator navigation and live monitoring.
* **Sensor Array:** pH, conductivity/TDS, turbidity, temperature, and color/optical sensing to profile incoming waste streams and monitor treatment progress[cite: 1, 2].
* **Actuation & Safety:** Peristaltic dosing pumps, automated valves, stirring/filtration stages, and hardware interlocks gating the discharge valve[cite: 1, 2].

### Role of Edge AI Inference
* **Waste Stream Classification:** Classifies incoming effluents (e.g., acidic, basic, dye/turbid, or salt/metal-bearing streams) from multi-sensor fingerprints[cite: 1, 2].
* **Sensor Fault & Anomaly Detection:** Cross-checks sensor behavior over time to catch drifted or disconnected probes instead of trusting single raw threshold triggers.
* **Completion Verification:** Locks discharge until post-treatment sensor stability confirms safe neutralization/filtration, eliminating Version 2's premature release and false-claim bugs.

### On-Screen Operator Experience
* **Guided Workflow:** The large M5Stack Tab5 display walks workshop, laundry, or lab operators through each stage clearly.
* **Live Verification & Logs:** Displays real-time sensor readings, safety interlock status, and tamper-evident disposal records for accountability.

---

## 4. Repository Contents
* `README.md` — Project overview, V1 → V2 → V3 engineering journey, and Version 3 architecture.
* `/archive-v1-v2/` — Historical proposals, business plans, and Version 2 technical documentation used during earlier school outreach and prototyping[cite: 1, 2, 3, 4, 5].
* `/v3-design/` — System block diagrams, sensor mapping, and M5Stack Tab5 UI/inference plans *(updated throughout the build phase)*.
