# SRC-010 — NeuroGrip Expanded Business Plan Presentation

**Original:** `NEUROGRIP.pdf`  
**Format:** PDF, 9 pages  
**Review:** Full extracted text reviewed; page visuals inspected.

> This is an expanded version of the NeuroGrip idea already represented in SRC-001. Figures and claims are source assertions, not independently verified.

## Concept and problem

NeuroGrip is described as an AI-adaptive tremor-cancellation glove for people with Parkinson's disease, initially targeting India and Europe. The deck frames tremor as a major barrier to daily activities and presents medication limitations, disruption to eating / writing / hobbies, and gaps in treatment access.

It gives headline figures including 10M+ global PD patients, approximately 1.2M in Europe, approximately 1M in India, and 70–90% experiencing tremor. Each statistic needs validation against a primary clinical or epidemiological source and a clearly defined population.

## Market opportunity

The deck states:
- $798M global wearable tremor-therapy market in 2025.
- 10.7% CAGR to $2.25B by 2035.
- Approximately $240M European share.
- 45% market share for gloves by 2035.

It proposes Europe as the entry market and India as the longer-term volume market, with hospital and neurology-clinic procurement as the initial route.

## Product and technical architecture

- IMU sensing at 1 kHz.
- On-device ML to distinguish 3–8 Hz tremor from voluntary movement.
- Active counterforce from micro-actuators, rather than passive resistance.
- Patient-specific recalibration loop.
- Targeted activity use rather than all-day wear.
- BLE telemetry and clinician app.
- Proposed components: LSM6DS3 / ICM-42688-class IMU, STM32F4 / Teensy MCU, small BLDC actuators, LiPo pack and BMS, TinyML / TensorFlow Lite, BLE 5.0, and CAN communication between modules.
- Deck estimates small-batch BOM of $150–250 and 1,000+ volume BOM of $80–130, plus assembly / housing.

The deck explicitly maps components to Formula Student parallels: driverless sensing, ECU / torque-vectoring control, wheel motors, EV BMS, intent prediction, and CAN networks.

## Business model and economics

- Hardware sale at €3,500 globally.
- Optional clinician service contract at €200 per unit per year.
- At 500+ units: BOM €130–180, assembly €60–80, MDR / CE amortisation €60–80, channel / distributor 15% (€525), and claimed gross margin 73–77%.
- At fewer than 100 units: BOM €250–350, assembly €100–150, regulatory allocation €400–700, channel €525, and claimed gross margin 28–43%.
- Target acquirers named: Medtronic, Abbott, Philips Healthcare.
- Five-year model: zero revenue in Years 1–2; €1.05M in Year 3; €3.15M in Year 4; €8.4M in Year 5. The detailed table gives net P&L of -€550K, -€680K, -€120K, +€1.4M, and +€4.8M respectively.

## Customer segments and go-to-market

- Primary buyer: neurology departments at teaching hospitals.
- Secondary buyer: movement-disorder clinics and private neurologists.
- End user / later channel: patients via insurance and reimbursement after regulatory and clinical evidence.
- Proposed roadmap: bench prototype → small feasibility study → EU MDR clinical investigation → commercial hospital sales.
- Prototype phase: IMU + STM32 + 1–2 finger actuators; target 70%+ tremor reduction in a bench test.
- Human feasibility study: 5–10 participants with ethics approval.
- Later clinical investigation: 30–50 participants and multi-site follow-up.
- The deck itself acknowledges that CE MDR Class IIa timing of 30–36 months is more realistic than 18–24 months.

## Critical diligence

1. Establish whether active cancellation can distinguish tremor from voluntary movement robustly across users and tasks.
2. Test actuator force, response, heat, noise, weight, comfort, pinch / grip safety, and battery life.
3. Do not claim clinical efficacy from simulated tremor-jig results.
4. Determine actual medical-device classification and regulatory pathway with qualified regulatory advice; do not assume the proposed classes or timelines.
5. Verify all epidemiology, competitor, NHS pilot, reimbursement, and market-size claims.
6. Reconcile pricing: earlier NeuroGrip source notes use €449 or €461.80, whereas this expanded deck uses €3,500.
7. Reconcile COGS and margin: this deck's early-stage and mature cost models differ substantially from the earlier BPEFS versions.
8. Rebuild the five-year financial model; verify unit volumes, revenue, gross profit, fixed costs, cash burn, and funding need.
9. Establish IP ownership and freedom to operate around tremor detection, adaptive control, and actuation.

## BPP lesson

This deck is the strongest NeuroGrip technical and commercial expansion in the batch, but it should be treated as a new model version, not merged numerically with SRC-001 or SRC-002. Its explicit mapping to Formula Student sensing, controls, motors, BMS, and CAN makes the technology-transfer narrative clear.
