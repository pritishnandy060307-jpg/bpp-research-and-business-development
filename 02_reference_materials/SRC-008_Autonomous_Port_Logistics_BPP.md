# SRC-008 — Enhancing Port Logistics with Autonomous Technology

**Original:** `Enhancing Port Logistics with Autonomous Technology.pptx`  
**Format:** PowerPoint, 6 slides  
**Review:** Full slide text reviewed; key diagrams inspected.  
**Concept:** Autonomous integrations for container logistics.

> All statistics, deployments, performance outcomes, and financial estimates below are claims presented in the deck, not independently verified facts.

## Problem and market framing

The deck describes port congestion caused by vessel bunching, manual horizontal transport, labour constraints, and poor real-time coordination. It states:
- Global trade volume of $33T in 2024.
- 53 automated container terminals, described as 4% of global capacity.
- Port waiting-time examples: Rotterdam 1.8–9.1 days; Antwerp 2.41–4.8 days; Singapore 1.53–9.0 days; Shanghai 1.85–2.0 days; JNPA 1.3–2.0 days; Busan 0–1.14 days.
- Equipment mix: AGVs 32%, straddle carriers / cranes 28%, forklifts / trucks 22%, other 18%.
- Regional market-share claims: APAC 45.8%, North America 28.2%, Europe 17.2%; CAGR estimates are also shown.

## Proposed solution

Battery-electric autonomous vehicles capable of moving up to 70-ton payloads, with lift AGVs and buffer zones to decouple quay-crane and yard operations. The deck's strategic claim is that autonomous lift AGVs can pick up and place containers independently, reducing interdependence between cranes and horizontal transport.

## Technical architecture

**Sense → localise → plan → act**, with:
- LiDAR point clouds for 3D spatial perception.
- Semantic camera vision for container IDs, plates, machinery, and lane markings.
- Radar for fog, rain, and low-light conditions.
- Terrain segmentation for rails, uneven dock surfaces, and lashing equipment.
- LiDAR SLAM for GNSS-denied positioning.
- IMU, wheel-speed, and steering-angle sensor fusion.
- Drift compensation and loop closure.
- Dynamic route planning and kinematic control to avoid abrupt manoeuvres with heavy payloads.
- V2X fleet orchestration and lane reservation.
- Safety Instrumented Functions and watchdog-triggered emergency stops.

The slide gives a positioning-accuracy target of ±25 mm.

## Evidence and performance claims

The deck cites:
- Port of Montreal simulation: truck turn time 88.2 → 32.86 minutes (-62.7%), queues reduced 59%, throughput 187 → 223 trucks/cycle.
- Port of Felixstowe: 100 electric autonomous Q-Trucks, 660+ days mixed-traffic operation, 334,000+ TEU moves.
- JNPA: 7.94M TEUs in 2025 and 27.29-hour vessel turnaround.
- Rotterdam and Qingdao examples of loading-time, fuel, and efficiency improvements.

These examples require source-by-source verification and careful separation of simulations from live deployments.

## Business model

RaaS and cloud orchestration:
- Traditional fleet CapEx described as $50M–$500M+.
- A 50-AGV fleet example: $45M–$70M upfront CapEx and infrastructure versus $2.8M–$6.6M Year-1 OpEx under RaaS.
- Claimed payback: 5–7 years for CapEx versus 6–12 months for RaaS.
- SaaS terminal operating systems, AI, and digital-twin orchestration are presented as complementary services.
- Global SaaS market figure in the deck: $435.41B for 2026.

## BPP strengths

- Strong operational problem with quantifiable costs and throughput implications.
- A clear Formula Student technology-transfer route through autonomy, sensing, controls, embedded systems, and vehicle integration.
- Technical stack is more detailed than a generic autonomous-vehicle pitch.
- RaaS aligns vendor revenue with customer access to automation without major upfront purchases.

## Critical diligence

1. Validate the count and definition of automated terminals; distinguish fully automated terminals from partially automated operations.
2. Verify port waiting-time data, dates, and whether figures refer to vessel anchorage, berth waiting, or container dwell.
3. Verify every deployment example and separate measured results from simulation outputs.
4. Define vehicle type, payload, duty cycle, route, charging, and site operating constraints.
5. Build safety case for mixed traffic, pedestrians, cranes, container handling, communications loss, and emergency recovery.
6. Quantify capex, fleet utilisation, maintenance, battery replacement, charging infrastructure, insurance, and service staffing.
7. Establish the first buyer and pilot pathway; ports have long procurement and integration cycles.
8. Clarify whether the proposed product is an autonomous vehicle, a retrofit autonomy kit, a fleet orchestration system, or an integrated package.

## BPP lesson

A port-logistics proposition has a credible engineering link to Formula Student autonomy and vehicle systems, but the pitch must narrow the product and buyer. A full 70-ton autonomous port vehicle is a much larger capital and safety undertaking than a retrofit autonomy / fleet-coordination product.
