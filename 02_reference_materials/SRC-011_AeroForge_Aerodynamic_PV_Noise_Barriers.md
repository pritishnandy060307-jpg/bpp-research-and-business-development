# SRC-011 — AeroForge: Aerodynamic Photovoltaic Noise Barrier Panels

**Original:** `Rujula.pdf`  
**Format:** PDF, 8 pages  
**Review:** Full extracted text reviewed; diagrams / charts inspected.

> Market, acoustic, structural, energy-yield, cost, and performance values are claims or estimates in the source. Several are explicitly labelled low-confidence or dependent on field validation.

## Concept

AeroForge proposes modular noise-barrier panels for road and rail corridors combining:
- CFD-optimised curved aerodynamic geometry derived from a Formula Student front wing.
- Porous acoustic composite surfaces.
- Integrated bifacial photovoltaic panels.
- Embedded microphones, accelerometers, and anemometers for noise and structural monitoring.
- Modular panel replacement and retrofit mounting.

The source positions railways as the initial market because of concentrated procurement and more predictable acoustic test conditions.

## Problem and market

The deck cites noise-related health burden and economic cost in Europe, exposure statistics, EU environmental-noise regulation, and emerging Indian infrastructure demand. It claims conventional barriers suffer from acoustic limitations, wind fatigue, no energy-revenue layer, lack of monitoring, and expensive monolithic maintenance.

Market figures presented include:
- Global noise-barrier market: $6.78B → $10.3B by 2032.
- Photovoltaic noise barriers: $4.55B → $7.40B by 2031.
- Smart / IoT noise barriers: $1.68B → $3.22B by 2033.

These categories may overlap and must not be summed without checking definitions.

## Engineering proposition

**Acoustics**
- Curved profile is claimed to extend diffraction path and provide an additional 2–4 dB in the 500–2000 Hz band.
- Porous GFRP / polycarbonate composite is estimated at 8–12 dB insertion loss.
- The deck warns that a 20 dB upper bound applies only under laboratory conditions and that field performance can be 3–5 dB lower.
- Transparent sections are acoustically weaker; a hybrid layout is proposed.

**Aerodynamics / structures**
- Curved leading edge is claimed to reduce vortex-induced vibration, but the deck explicitly labels the approximately 40% reduction under 25 m/s crosswind as low confidence pending wind-tunnel validation.
- Rail dynamic loading requires BS EN 14067-4 analysis.

**PV**
- Vertical bifacial panels are estimated to yield 70% of horizontal output.
- Estimated net generation: 12–18 MWh/km/year.
- Energy generation is intended to power sensing and feed surplus to the grid.

**Sensing / maintenance**
- MEMS microphones, piezo accelerometers, and anemometers.
- Panel-level modular replacement, predictive maintenance, and a target >10-year MTBF.

## Manufacturing and deployment

- Recycled GFRP compression-moulded panels.
- Injection-moulded polycarbonate sections.
- Target panel mass below 35 kg/m².
- Retrofit clip-on mounting to existing posts.
- 200 m rail-corridor pilot to generate EN 1793-5 field insertion-loss evidence.
- Proposed staged TRL progression from concept (TRL 3) to lab-tested prototype and pilot validation.

## Business model

- B2G infrastructure contracts: €1M–3M/km for highways; €2M–5M/km for rail (source estimates).
- Energy feed-in: €4K–8K/km/year.
- Data SaaS: €5K–15K/barrier-km/year.
- Conventional vs proposed lifecycle-cost comparison is used to justify a 15–25% premium.
- Go-to-market: EU rail pilot → EPC partnerships → global urban noise corridors → India rail / RRTS.

## Critical diligence

1. The acoustic insertion-loss claim needs independent lab testing and in-situ EN 1793-5 evidence.
2. Validate whether curved geometry actually improves receiver-side acoustic performance across relevant frequencies and geometries.
3. CFD is not a substitute for wind-tunnel / structural fatigue testing; validate vortex and train-passage pressure loads.
4. Check PV yield assumptions for orientation, shading, soiling, albedo, and grid interconnection.
5. Verify the lifecycle-cost comparison using like-for-like scope, discount rate, maintenance, replacement, and energy assumptions.
6. Confirm procurement standards, product certification, ownership of right-of-way, and public tender timelines.
7. Clarify whether the business is a panel manufacturer, EPC supplier, licensed design, or monitoring / retrofit provider.
8. Treat adaptive tilt as future scope; the deck itself excludes it from V1 because of maintenance complexity.

## BPP lesson

AeroForge has a strong and explicit aerodynamics-to-infrastructure transfer story. Its main risk is the gap between simulation-level claims and field-certified infrastructure performance. The 200 m pilot and acoustic certification are gating milestones.
