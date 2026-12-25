# SRC-012 — QuarryHaul: Autonomous Mining and Quarry Haulage

**Original:** `Shibam.pptx`  
**Format:** PowerPoint, 9 slides  
**Review:** Full slide text reviewed; slide 4 and slide 9 contain little or no extractable text.

> All performance, market, competitor, cost, and revenue figures are claims / projections in the source and require verification.

## Concept

QuarryHaul proposes autonomous electric haulage for quarries, open-pit mines, and aggregate operations, with a stated mission to make autonomous haulage accessible to mid-sized operators rather than only the largest mines.

## Problem

The deck highlights powered-haulage fatalities, fatigue, labour shortages, and high operating expenditure. It cites MSHA fatality figures and Caterpillar autonomous fleet deployment as market validation.

## Market

The deck states:
- $20B TAM in mining automation.
- Autonomous mining trucks market growing from $1.12B in 2024 to $6.47B in 2032, with 25.1% CAGR.
- Asia-Pacific share of 39%.
- Autonomous equipment market figures of $4.48B → $11.86B.
- Caterpillar fleet and deployment milestones.

Definitions and market boundaries need to be checked; the figures may refer to overlapping market categories.

## Proposed system

- 50-ton payload EV chassis with 300 kWh battery.
- Geofenced fixed loops and pre-mapped routes.
- Claimed 8-hour continuous operation.
- Four-wheel independent drive, traction control, regenerative braking.
- RTK-GNSS and camera / thermal perception.
- Edge AI obstacle classification.
- V2X truck coordination, private 5G / LTE.
- Fleet management, path planning, predictive tyre / brake analytics, and OTA updates.
- Deployment tiers from ADAS to L4 autonomy, depending on site maturity.

The deck contrasts a camera-first / GNSS-assisted lower-cost stack with LiDAR-heavy systems. This requires careful assessment of dust, fog, occlusion, GNSS multipath, and safety-critical perception performance.

## Business model and projections

- RaaS subscription: $3M per fleet per year for 5–10 trucks.
- Predictive analytics add-on: $200K per fleet per year.
- Maintenance, charging, and 24/7 support bundled.
- Per-truck cost stated as $1.5M.
- Fleet payback: 12 months.
- RaaS gross margin: 55%.
- Year 5 projection: 50 fleets × $3.2M = $160M ARR.
- Target segments: mid-size quarries, open-pit mines, aggregate producers.

## Critical diligence

1. Validate whether 50-ton payload and 300 kWh battery can meet the claimed duty cycle, terrain, grade, and 8-hour operation.
2. Clarify whether this is a new vehicle platform, autonomy retrofit, or mixed ADAS-to-L4 product.
3. Build a detailed energy / charging / cycle-time model for the site.
4. Establish perception performance in dust, rain, night, and GNSS-denied conditions; camera-first architecture needs a robust redundancy argument.
5. Develop a mining-specific safety case, remote operations model, and recovery procedure.
6. Check insurance, mine regulations, OEM warranties, and site integration.
7. Recalculate per-truck economics, customer payback, RaaS gross margin, and fleet revenue.
8. Explain how a student venture finances, manufactures, services, and insures a $1.5M vehicle.

## BPP lesson

The mid-sized quarry niche is a useful differentiation angle, but a complete 50-ton autonomous electric truck is capital-intensive and difficult to validate. A narrower retrofit autonomy kit, safety-assist system, or fleet-optimisation module may be a more credible initial product.
