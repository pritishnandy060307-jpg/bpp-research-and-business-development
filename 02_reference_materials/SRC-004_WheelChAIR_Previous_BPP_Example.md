# SRC-004 — WheelChAIR Previous BPP Example

**Original upload:** `WheelChAIR- Arnav.pptx`  
**Format / length:** PowerPoint, 5 slides  
**Review status:** Slide text reviewed; visuals inspected  
**Use:** Example of transferring Formula Student autonomous technology to an airport mobility service.

> All market and financial figures below are claims or projections presented in the deck, not independently verified facts.

## Concept

**WheelChAIR** is presented as an autonomous wheelchair service for high-traffic airports, aimed at passengers requiring reduced-mobility (PRM) assistance.

## Slide-by-slide structure

### Slide 1 — Problem
The deck frames airport PRM assistance as strained by:
- 21% of air travellers being aged 60+ (source claim).
- Peak-hour waits exceeding one hour (source claim).
- One staff member handling multiple PRM passengers (source claim).
- Physical strain and staff turnover.
- Regulatory non-compliance risk under EU Regulation EC 1107/2006.
- Rising demand and staffing constraints.

### Slide 2 — Market size
- TAM: $11.4B overall wheelchair market projection by 2032.
- SAM: $2.3B airport PRM systems by 2032.
- SOM: $100M European airport PRM sector obtainable over five years.
- Deck references 7.6% CAGR and an 8.0–10.8% CAGR range.
- It proposes 3–5 pilot airports in Year 1, focused on mid-to-large European airports with more than 10M passengers annually.

**Audit requirement:** the deck's TAM, SAM, CAGR and SOM sources / definitions need to be checked for consistency, geography, market boundaries, and double counting.

### Slide 3 — Solution
Passenger summons a unit through an app or terminal kiosk, selects a destination, and is transported at walking speed. The chair is described as using indoor SLAM navigation, obstacle avoidance, autonomous return, and charging.

The autonomy flow is:
1. Passenger summons unit.
2. LiDAR and 360-degree stereo cameras build a live map.
3. On-board processor plans and replans a route.
4. Auto-braking and a speed cap are used during transit.
5. Unit returns to a charging / staging base.

The deck cites WHILL autonomous chair deployments at Detroit Metro and San José International airports as a precedent.

### Slide 4 — Technology stack
The deck says core IP is derived from a Formula Student drive-by-wire controller and real-time SLAM system. It describes:
- Electronic steering, speed, and braking control.
- LiDAR and stereo-camera mapping.
- GPS-independent indoor navigation.
- On-vehicle processing and low-latency route planning.
- Fleet management, encrypted radio link, status dashboard, OTA updates, and remote emergency override.
- An independent auto-braking failsafe.

The claimed 0.8m obstacle zone and <50ms latency require engineering validation and safety-case evidence before being repeated as performance claims.

### Slide 5 — Business model
- Robotics-as-a-Service (RaaS) subscription to airports.
- Startup retains fleet ownership; airports avoid upfront CapEx.
- Deck cites 1.3–2.0 year payback and an 18-month break-even target.
- Revenue projections: $1.5M Year 1 and $12M Year 3.
- Funding ask: $1.5M for 15% equity, with stated pre-money valuation of approximately $8.5M.
- Funding allocation: 35% hardware ruggedisation / pilot fleet; 25% marketing; 25% regulatory and aviation safety certification; 15% software refinement.
- Deck targets cash-positive by Year 2 and proposes expansion into hospitals and cargo logistics in Year 3.

## What the example demonstrates

- A clear Formula Student technology-transfer story.
- Problem → solution → technical stack → market → business model / funding narrative.
- Recurring revenue via RaaS rather than a one-off hardware sale.
- A product proposition tied to a real operating environment.

## Key weaknesses / diligence questions

1. Validate every market statistic and cited source.
2. Clarify who purchases, operates, insures, and maintains the fleet.
3. Quantify airport labour savings, service-level improvements, utilisation, and total cost of ownership.
4. Establish regulatory classification, passenger safety standards, airport approval path, cybersecurity, and liability.
5. Build fleet-level unit economics: vehicle cost, maintenance, charging, downtime, staffing, deployment, and replacement.
6. Explain pilot conversion, procurement cycles, and sales-cycle length.
7. Validate RaaS payback and the revenue forecast with a bottom-up deployment model.
8. Demonstrate that the Formula Student-derived technology is transferable and robust enough for passenger transport.

## BPP lessons

WheelChAIR is especially relevant because it illustrates the required Formula Student connection: the business idea is not merely a generic mobility product; the deck positions the autonomous stack from the race car as the enabling technology.
