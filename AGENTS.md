# Codex Repository Instructions

These instructions apply to all work in this repository.

## Assignment constraints
- Treat the user's BPP Assignment 1 brief and the official competition rules as controlling. If the two conflict, identify the conflict; do not silently choose.
- Q1: generate as many viable ideas as evidence supports (at least 3 only if at least 3 pass all hard gates). Explain each in approximately 100 words and explicitly identify (1) the component/technology from the team's current car, (2) the problem solved, and (3) the paying customer.
- Q2: select exactly ONE idea from Q1 and create exactly four slides, in this order: Problem; Solution; Current options / competition analysis; Market scope.
- The submitted artifact must be one PDF, with Q1 before the four Q2 slides. Do not add extra Q2 slides.
- The component must already be used on the team's actual current car and must be used exactly as it exists. No redesigned, modified, hypothetical, or future component; no business concept dependent on modifying it.
- Cite the exact repository file and section proving the component is on the current car, and the exact competition rule proving eligibility. Historical examples and a student's skills/resume are not proof of current-car fit.

## Evidence and integrity
- Never fabricate current-car inventory, rules, customers, interviews, demand, competitors, prices, test results, market size, costs, or citations.
- Distinguish FACT, ESTIMATE, ASSUMPTION, HYPOTHESIS, and OPEN claims. Show arithmetic and inputs for estimates.
- Prefer official rulebooks, primary manufacturer/product pages, government/industry datasets, filings, and credible research. Record URL, publisher, date/access date, geography, and the exact claim supported.
- Verify competition eligibility against the applicable season/version of the official rulebook. If the rulebook or current-car evidence is missing, mark the gate BLOCKED; do not infer eligibility.
- Do not merge financial assumptions from different reference projects without reconciling their scope and provenance.
- Be sceptical: identify failure modes, substitutes, adoption barriers, regulatory constraints, and reasons a buyer may not pay.
- A commercially attractive concept that fails a hard gate must be rejected.
- If fewer than three ideas pass, report the actual number. If none pass, do not invent a winner; document the blocker and provide a clear evidence request.

## Required workflow
1. Read the assignment brief, all relevant repository references, official competition rules, and `notes/STATE.md` at the start of every pass.
2. Inventory current-car components and technologies from authoritative project documentation. Build a traceable component-to-file/section evidence table.
3. Generate at least 30 raw concepts across multiple sectors, then apply every hard gate before scoring.
4. Score only hard-gate survivors (0–10 each) for customer pain, willingness to pay, differentiation, feasibility, cost/accessibility, and market potential. Explain weights and evidence.
5. Research the five strongest survivors where available: direct competitors, substitutes, actual prices, customer segments, and TAM/SAM/SOM with transparent arithmetic. Do not invent market numbers.
6. Conduct a sceptical judge review. Re-check the weakest and highest-impact claims, then revise or reject.
7. Select one concept only if evidence supports it; keep Q1/Q2 consistent.
8. Produce the PDF and a verification report. Verify the PDF opens, Q1 precedes exactly four Q2 slides, slide titles/order are correct, and the file is readable.
9. Update `notes/STATE.md` after each major milestone and preserve the last valid PDF if a later attempt fails.

## Output files
- `notes/STATE.md`: progress, evidence gaps, gate outcomes, score table, rejected concepts, next actions.
- `out/assignment1.pdf`: final single-PDF submission (Q1 then exactly four Q2 slides).
- `out/verify.md`: assumptions, evidence links, arithmetic, unresolved claims, and a human-review checklist.
- Keep intermediate research and source notes in the existing repository structure.

## Execution discipline
- Work iteratively and commit meaningful milestones.
- Do not pad work to consume a time allowance. Stop when deliverables are verifiably complete or when a critical evidence/access blocker prevents honest completion.
- Do not claim that a task, test, export, or commit succeeded unless the tool output verifies it.
- Before any final submission, report what is complete, what remains uncertain, and what the user must personally verify.


## Mandatory post-completion independent review handoff
- Do not treat Codex's own declaration of completion as final approval or submission-ready sign-off.
- Once the deliverables appear complete, perform a separate adversarial audit pass from a clean reread: reopen the assignment, rulebook, current-car evidence, all cited sources, Q1, each of the four Q2 slides, the PDF, and verify.md. Check every hard gate and every material claim against its source. Recalculate market sizing and unit economics independently; inspect the rendered PDF page-by-page for content, legibility, and exact structure.
- Fix every issue found, update the verification report and STATE, commit the corrections, then repeat the audit. If a claim cannot be verified, downgrade/remove it or mark the deliverable blocked; never conceal the gap.
- After the final Codex audit passes (or a blocker is reached), stop and provide a concise handoff with commit SHA, exact file links, audit findings, unresolved risks, and the precise files/sections that need external review. Do not claim that ChatGPT has independently reviewed the result.
- The user explicitly requires a second inspection by ChatGPT after Codex completes. Therefore, completion is a handoff point, not final acceptance: preserve all artifacts and wait for the user to return to this conversation so ChatGPT can inspect the actual committed files and PDF before the work is treated as approved.
