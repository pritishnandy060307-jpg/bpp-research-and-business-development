# Reference Synthesis — Batch 02

**Sources:** SRC-006 to SRC-013  
**Status:** Reviewed; concepts remain unvalidated.

## 1. New concepts covered

| Source | Concept | Main Formula Student technology-transfer link |
|---|---|---|
| SRC-006 | FS-Grid | FS vehicle / competition data, simulation, fan engagement, digital platform |
| SRC-008 | Autonomous port logistics | Autonomy, SLAM, sensor fusion, vehicle control, fleet orchestration |
| SRC-009 | EquiDrive | Steer-by-wire, active suspension, MPC, VCU, CAN |
| SRC-010 | NeuroGrip (expanded) | IMU sensing, embedded control, actuators, BMS, TinyML, CAN |
| SRC-011 | AeroForge | Front-wing CFD / aerodynamics, composites, sensing, structural monitoring |
| SRC-012 | QuarryHaul | EV powertrain, autonomy, perception, controls, fleet management |
| SRC-013 | ThermoRide | Battery pack, BMS, thermal modelling, sensing, embedded control |

SRC-007 is the working slide template and sets the instruction to prepare three ideas using five content areas: problem, market size, solution, tech stack, and business model.

## 2. Cross-concept comparison

### Digital / software-led
**FS-Grid** has lower physical prototyping burden than heavy autonomous vehicles or infrastructure hardware, but the deck needs a much stronger proof of paying customer, audience acquisition, IP / content licensing, and defensible differentiation. The deck is largely image-led; several slide details need manual review.

### Autonomous industrial mobility
**Port logistics** and **QuarryHaul** share autonomy, fleet orchestration, and RaaS. Their addressable customers have expensive operational problems, but the product scope is very ambitious: heavy vehicles, safety-critical perception, site integration, charging, and long enterprise procurement cycles. A narrower retrofit kit or software / fleet optimisation wedge may be more credible.

### Driver ergonomics / adaptive control
**EquiDrive** has a direct vehicle-control connection and measurable potential value in driver comfort and retention. Its proposed system combines several safety-critical features. The first product should be narrowed to one measurable, testable intervention rather than bundling steer-by-wire, active suspension, biometrics, and braking adaptation.

### MedTech
**Expanded NeuroGrip** adds a much clearer Formula Student component mapping and a staged prototype-to-clinical-to-regulatory roadmap. It remains a medical-device programme with significant clinical, regulatory, IP, and validation burden. Its pricing and financial model conflict with earlier NeuroGrip / TremorGlove versions; do not merge the assumptions.

### Infrastructure / aerodynamics
**AeroForge** has one of the clearest explicit links from Formula Student aerodynamics to an external product: CFD-shaped noise-barrier geometry, composites, PV, and embedded monitoring. The major gate is field evidence: acoustic insertion loss, wind / train loading, durability, PV yield, and public procurement certification. The source itself labels some CFD-derived vibration claims low confidence and treats field certification as a gating milestone.

### EV battery systems
**ThermoRide** maps naturally to Formula Student battery, BMS, thermal modelling, and embedded electronics. It requires controlled pack testing and OEM validation. Cooling, cycle-life extension, warranty savings, and mass-market adoption claims must be measured rather than asserted.

## 3. Early feasibility / risk lens

| Concept | Prototype feasibility | Regulatory / safety burden | Capital intensity | Main proof needed |
|---|---|---|---|---|
| FS-Grid | High for software MVP | Low–medium (IP / privacy / platform) | Low–medium | User retention, paying teams / sponsors, acquisition cost |
| Port logistics | Low for full vehicle; medium for narrow module | Very high | Very high | Site pilot, safety case, measured throughput / utilisation |
| EquiDrive | Medium for a non-safety-critical vibration demonstrator | High if steering / braking modified | High | Measured vibration reduction and retrofit approval path |
| NeuroGrip | Medium for bench prototype; low for clinical product | Very high | High | Tremor-vs-intent discrimination, safe actuation, clinical evidence |
| AeroForge | Medium for coupons / scaled prototype | High for public infrastructure | High | Acoustic lab + field data, structural and wind validation |
| QuarryHaul | Low for full 50-ton autonomous EV | Very high | Very high | Duty-cycle model, perception safety, mine pilot, cost validation |
| ThermoRide | Medium for instrumented thermal demonstrator | High for OEM integration / battery safety | Medium–high | Thermal bench tests, cycle-life evidence, OEM design-in |

This is a qualitative research filter, not a final ranking. Team resources, access, IP ownership, and customer evidence remain unknown.

## 4. Red flags across the new batch

- Several market-size figures may overlap or mix adjacent categories. TAM / SAM / SOM must be rebuilt bottom-up.
- Simulated performance is sometimes presented beside live deployment evidence. Keep the evidence types separate.
- Safety-critical claims require a formal safety argument, not just a technology stack diagram.
- RaaS payback claims require full lifecycle economics and utilisation assumptions.
- Medical / infrastructure / automotive regulatory pathways are often more expensive and time-consuming than early pitch slides imply.
- Claims such as “first”, “only”, “zero”, or “guaranteed” need exceptional evidence and should be avoided until proven.
- The BPP slides are not a substitute for primary-source research, customer discovery, or an engineering validation plan.

## 5. What looks most useful for our next research step

1. Use the BPP template to create a consistent 5-slide comparison for three shortlisted concepts.
2. Map each concept to an actual Formula Student component, dataset, process, or subsystem and identify IP ownership.
3. Choose a narrow MVP with an experiment that can be completed by the team.
4. Conduct customer discovery before locking the TAM or business model.
5. Build one transparent unit-economics model with sensitivities, not headline-only projections.
6. Keep source claims, verified facts, assumptions, and our own estimates in separate columns.

## 6. Current conclusion

Do not select a final concept based on the polish of the pitch deck. The strongest next move is to compare concepts on Formula Student relevance, customer pain, MVP feasibility, measurable advantage, validation cost, regulatory exposure, and commercial path. AeroForge, ThermoRide, a narrow EquiDrive subsystem, and a narrow port-autonomy module each have a plausible technical origin, but none is validated yet.
