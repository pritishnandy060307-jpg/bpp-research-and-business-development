# SRC-001 — IIT Bombay BPEFS: NeuroGrip

**Original upload:** `IIT Bombay_BPEFS(1).pdf`  
**Format / length:** PDF, 2 pages  
**Review status:** Text and page visuals reviewed  
**Use:** Prior BPEFS example; product proposition, technical differentiation, cost structure, funding ask, investor returns.

> This is a source transcription and structured note, not an independent verification of the claims or figures.

## Page 1 — Product and market proposition

**Product:** NeuroGrip, described as an AI-adaptive tremor-cancellation glove using active counter-actuation.

**Problem framing in source:** It states that around 80% of people living with Parkinson's disease experience disabling tremor at some stage, and describes impacts on eating, writing, and holding hands. It also states tremor may become increasingly resistant to medication over time.

**Market figures stated:**
- TAM: €9.2B, described as worldwide clinical therapies, diagnostics, and surgical procedures for Parkinson's disease and Essential Tremor.
- Global wearable-device market for Parkinson's tremor and Essential Tremor: €0.75B.
- Initial India opportunity: estimated €26M.

**Differentiation claimed:**
- Learns an individual patient's tremor signature.
- Adapts to medication cycles and disease progression.
- Selectively cancels involuntary motion while preserving voluntary movement.
- Finger-level actuation, contrasted with weighted gloves and wrist-only devices.
- Telemetry to a companion app for longitudinal trends and potential clinical insights.

**Architecture visual on page 1:** The diagram depicts a sequence of sensing vibrations, determining pattern/frequency/intensity, and counter-actuation. A second architecture row labels an IMU sensing yaw, a data/actuator node PCB computing steering requirements, and a steering actuator rotating a pinion to turn wheels left/right. The visual appears to contain terminology carried over from a steering-control architecture; this should be checked before reusing the diagram for a glove.

## Page 2 — Unit economics and investment

| Item | Figure in source |
|---|---:|
| Electronic bill of materials | €123.04 |
| Mechanical assembly | €11.82 |
| Labour and overheads | €6.51 |
| Regulatory compliance | €16.81 |
| Total COGS / unit | €158.18 |
| Retail selling price | €449.00 |
| Gross profit / unit | €290.82 |
| Gross margin | Approximately 65% |
| Investment requested | €850,000 |
| Investor equity | 20% |
| Post-money valuation | €4.14M |
| Inventory allocation | €790,900 |
| Marketing allocation | €31,994 |
| Buffer / working capital | €27,156 |

The source says the business is past POC, has received CDSCO, FDA, ISO and IEC approvals, and sold 200 units in the prior year. These are **claims in the source**, not independently verified facts.

**Returns stated:** 3.7x / 6.1x / 9.5x invested capital and 57.2% / 79.1% / 100.5% IRR for conservative / base / optimistic cases.

## Questions and audit flags

1. Verify the disease prevalence claim and define the population / denominator.
2. Rebuild TAM, wearable SAM, and India SOM from traceable sources; the source's broad clinical TAM should not be presented as the glove's addressable market.
3. Obtain evidence for regulatory approvals and clarify exact product classification and jurisdictions.
4. Verify the claimed 200-unit sales with customer / invoice evidence.
5. Reconcile COGS components, annual inflation, and the investment inventory arithmetic.
6. Request the underlying five-year financial model supporting ROI and IRR.
7. Resolve the architecture diagram's apparent steering-system labels before using it.
8. Validate clinical efficacy, safety, voluntary-motion preservation, usability, and patient acceptance.

## BPP lessons

- The example links problem, technical differentiation, unit economics, investment ask, and investor returns.
- Its claims are useful as a structure reference, not as validated market evidence.
- For our work, distinguish total disease-treatment expenditure from the market actually served by a specific product.
