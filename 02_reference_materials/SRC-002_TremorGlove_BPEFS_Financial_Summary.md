# SRC-002 — TremorGlove BPEFS Financial Summary

**Original upload:** `TremorGlove_BPEFS.docx(1).pdf`  
**Format / length:** PDF, 2 pages (the parsed content contains one populated financial-summary page)  
**Review status:** Text and page visual reviewed  
**Use:** Detailed BPEFS financial-summary example.

> Figures below are transcribed from the source and have not been independently verified.

## Headline metrics

| Metric | Figure stated |
|---|---:|
| Investment requested | €850,000 |
| Investor equity stake | 15% |
| Unit selling price | €461.80 |
| Unit contribution margin | €304.04 (65.8%) |
| Break-even year | Year 1 |
| Pre-money valuation | €5.67M |
| Base-case money multiple | 3.8x |
| Conservative ROI / IRR | 169% / 21.9% |
| Base-case ROI / IRR | 277% / 30.4% |

## Cost stack

| Cost layer | €/unit |
|---|---:|
| Hardware BOM | 123.04 |
| Mechanical | 11.82 |
| Manufacturing labour and overhead | 15.05 |
| Regulatory (amortised) | 7.85 |
| **Total COGS** | **157.76** |
| Selling price | 461.80 |

The source describes the hardware BOM as sensors, MCUs and PCB; mechanical as a neoprene glove and 3D-printed frame; labour as four hours plus QC and packaging; and regulatory amortisation as CDSCO + CE/FDA + ISO 13485 divided by 500 units.

## Sales and financial assumptions stated

- Y1: 1,200 units at €461.80.
- Y2: 2,200 units.
- Y3: 3,000 units at €489.51, with an asserted 8% COGS reduction via volume.
- Y4: 4,500 units at €507.98.
- Y5: 6,000 units, with an asserted 20% COGS reduction via IMU substitution.
- OpEx scales from €83.1K in Y1 to €443.3K in Y5.
- Break-even is defined as fixed OpEx divided by contribution margin per unit.
- The source states that €850K pre-funds inventory for 5,000 customers and gives break-even units of 273 in Y1.

## Investment allocation

| Allocation | Figure |
|---|---:|
| Inventory — 5,000 units | €788,815 |
| Tooling and manufacturing setup | €23,090 |
| Buffer and working capital | €38,095 |
| **Total** | **€850,000** |

The source gives FX as €1 = ₹108.27 on 18 June 2026 and cites component-level BOM sources including DigiKey India, Amazon India, and Mouser.

## Critical comparison with SRC-001

This appears to be a related tremor-glove concept, but its financial assumptions differ from SRC-001:
- Selling price: €461.80 here vs €449.00 in SRC-001.
- COGS: €157.76 here vs €158.18 in SRC-001.
- Labour and overhead: €15.05 here vs €6.51 in SRC-001.
- Regulatory: €7.85 here vs €16.81 in SRC-001.
- Investor equity: 15% here vs 20% in SRC-001.
- Valuation: €5.67M pre-money here vs €4.14M post-money in SRC-001.

Do not combine these figures. Establish whether these are different versions, different accounting treatments, or different business assumptions.

## Audit questions

1. Confirm whether the €850K inventory ask and 5,000-unit inventory quantity reconcile to the stated COGS and other allocations.
2. Recalculate gross margin, contribution margin, ROI, IRR, and valuation from the underlying model.
3. Clarify whether regulatory costs are amortised over 500 units or another production volume.
4. Check the exit multiple assumptions and comparable-company evidence.
5. Validate sales ramp, regional expansion, and the IMU substitution cost-down.
6. Clarify whether the break-even calculation includes the full fixed-cost and inventory cash requirements.

## BPP lessons

A detailed cost stack, sales ramp, break-even formula, and investment allocation make a financial pitch more defensible. The underlying workbook and source evidence are still required.
