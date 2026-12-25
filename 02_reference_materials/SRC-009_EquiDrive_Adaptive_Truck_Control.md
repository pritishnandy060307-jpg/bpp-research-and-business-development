# SRC-009 — EquiDrive: Retrofittable Adaptive Control for Trucks

**Original:** `EquiDrive - Arnav.pptx`  
**Format:** PowerPoint, 5 slides  
**Review:** Full slide text reviewed.

> Claims and projections are transcribed from the deck and are not independently verified.

## Problem

The deck connects high driver turnover and its replacement cost with ergonomic and safety disadvantages faced by women in trucking. It states:
- 95% annual driver turnover at large truckload carriers.
- $8,234 average cost per driver exit.
- $3–5B annual churn cost to the US trucking industry.
- Female drivers represent 9.5–12.1% of the workforce.
- Female occupants have a higher risk of serious injury in certain crash conditions, citing UVA / NHTSA-related research.
- Road vibration, pedal geometry, and seatbelt fit are presented as contributors to fatigue and attrition.

## Solution

**EquiDrive** is presented as a retrofittable adaptive-control system combining:
- Drive-by-wire steering to remove the mechanical steering-column vibration path and tailor steering feel to the logged-in driver.
- Active suspension using model predictive control (MPC) to reduce cabin vibration.
- Biometric / weight-distribution seat sensors to load driver-specific settings.
- A vehicle control unit adjusting steering force, suspension damping, and braking thresholds.
- Emergency steering override.

The workflow is driver login → profile loading → drive-by-wire control → road disturbance sensing → MPC damping adjustment → emergency override.

## Tech stack and supply chain

- Active suspension and controllable damping.
- Road-surface sensing and MPC controller.
- Custom VCU PCB and seat sensors.
- Low-latency CAN integration.
- Chip supply resilience through multi-sourcing, buffer inventory, harmonised footprints, and digital traceability.

## Business model

- Hardware: $3,500 per truck.
- SaaS dashboard: $20 per truck per month.
- Deck uses $8,234 as average cost of a driver exit and argues one retained driver covers the hardware price.
- 100-truck fleet example: $350K hardware plus $24K annual recurring SaaS.
- Funding ask: $850K for 10% equity; stated pre-money valuation about $7.65M.
- Revenue projections: $2.6M Year 1 at 750 units; $52.5M Year 3 at 15,000 units plus SaaS.
- Funding allocation: crash simulation / digital twin, carrier pilots, regulatory compliance, and supply-chain buffering.

## BPP strengths

- Distinct customer problem and a buyer with measurable turnover costs.
- Hardware + SaaS revenue model.
- A clear vehicle-engineering origin in steer-by-wire, suspension control, sensing, and VCU integration.
- Potential to quantify value through driver comfort, retention, safety, and fleet downtime.

## Critical diligence

1. The product bundles multiple high-risk systems: steer-by-wire, active suspension, biometric sensing, and braking adaptation. A credible MVP should be much narrower.
2. Driver-specific settings should not alter safety-critical braking thresholds without a validated safety case.
3. The deck's 73% injury-risk statement and other sex-specific risk figures require careful verification and context; avoid simplistic claims that vehicle geometry alone explains disparities.
4. Prove vibration reduction on a real vehicle and define frequency bands, measurement locations, and test protocol.
5. Validate compatibility and retrofit certification requirements, including UNECE regulations and jurisdiction-specific vehicle approval.
6. Check whether the $3,500 hardware cost and $8,234 driver-exit cost are comparable in geography, fleet segment, and accounting basis.
7. Revenue forecast of 15,000 units by Year 3 needs a bottom-up customer acquisition and manufacturing plan.
8. Clarify the actual buyer: fleet owner, OEM, leasing company, or retrofit installer.

## BPP lesson

A focused ergonomic / vibration-reduction retrofit may be easier to prototype and validate than the full integrated EquiDrive architecture. Prove one measurable benefit before promising a complete safety-critical vehicle-control system.
