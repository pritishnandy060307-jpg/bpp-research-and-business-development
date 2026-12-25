# SRC-013 — ThermoRide: EV Battery Thermal Management

**Original:** `ThermoRide_Updated_v2.pptx`  
**Format:** PowerPoint, 8 slides  
**Review:** Full slide text reviewed; key market chart inspected.

> All market, technical-performance, competitor, and financial claims are source assertions and require independent validation.

## Concept

ThermoRide proposes a factory-integrated battery thermal-management module for Indian electric two-wheelers, sold to EV manufacturers, with optional fleet battery-health SaaS.

## Problem

The deck argues that battery heat in Indian operating conditions drives degradation, warranty claims, customer dissatisfaction, and a competitive gap versus EVs with active thermal management. It cites high ambient temperatures and intensive delivery-rider duty cycles.

## Solution and architecture

1. **Smart BMS:** cell voltage / temperature / SOC monitoring, Extended Kalman Filter SOH estimation, predictive alerts, CAN 2.0B and 4G connectivity.
2. **Thermal management:** RT42 phase-change material plates and a 6 W micro liquid-cooling loop. Claimed 8–10°C battery cooling at 47°C ambient and 30–40% cycle-life extension.
3. **Fleet SaaS:** battery-health dashboard, predictive maintenance, charge-cycle logging, range analytics, driver behaviour tracking, and optional white-label subscription.

The deck names TI BQ76952 as a BMS IC.

## Market sizing

The market-sizing slide (page 4) uses:
- TAM: Indian electric two-wheeler market, projected annual sales of about 10 million units by 2030.
- SAM: mass-market segment below ₹1.2 lakh, stated as more than 80% of volume and approximately 8 million units/year by 2030.
- SOM: 5% of SAM, or 500,000 units/year by Year 5.
- Claimed hardware revenue: ₹500–600 crore annually.

These are forecasts and assumptions, not contracted demand. Verify current sales, segment definitions, and the addressable OEM platform base.

## Competitive positioning

The deck compares ThermoRide with:
- Maxwell Energy Systems / ION Energy, described as BMS electronics-focused.
- Vertically integrated OEMs such as Ola, Ather, and TVS.
- Chinese BMS suppliers.
- OEM in-house development.

It claims a vendor-neutral drop-in module suited to Indian summer conditions and priced at ₹8,500–12,500 per unit, with ₹25K+ warranty savings. These claims require teardown / competitor verification and OEM interviews.

## Growth roadmap

- Year 1: 2–3 pilot OEM partnerships, 500–1,000 units, data collection, SaaS beta, AIS-156 Phase II certification.
- Year 3: 5+ OEM partnerships, 50,000+ units, 20,000+ connected vehicles, 3W / e-rickshaw expansion.
- Year 5: 500,000+ units, 200,000+ SaaS-connected vehicles, exports to Southeast Asia and Middle East.

## Critical diligence

1. Validate the thermal model and cell-level operating limits for the exact chemistry / pack geometry.
2. Test PCM latent-heat capacity, thermal conductivity, regeneration, mass, packaging, and lifecycle.
3. Quantify pump power, coolant reliability, leak risk, crash safety, and parasitic energy consumption.
4. Verify the claim that mass-market Indian scooters do not use active thermal management; distinguish active cooling from passive thermal design.
5. Measure real-world temperature reduction and cycle-life impact using controlled accelerated-life tests.
6. Confirm warranty economics with OEM claims data; do not assume all battery-related claims are preventable by cooling.
7. Establish vehicle integration, homologation, AIS-156 implications, functional safety, and warranty liability.
8. Rebuild the economics from a detailed BOM, manufacturing yield, OEM pricing, tooling, warranty reserve, and service costs.
9. Validate the 500,000-unit SOM with named OEM programmes and realistic design-win timelines.

## BPP lesson

ThermoRide offers a potentially credible Formula Student connection through battery systems, BMS, thermal modelling, sensing, and embedded control. A convincing BPP needs pack-level experimental evidence and OEM validation; a cooling claim alone is not a defensible product.
