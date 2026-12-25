# Codex Goal — BPP Assignment 1

This file is a prepared goal specification. It does **not** start a Codex Goal automatically. Open this repository in Codex and paste the block below into `/goal` only after reviewing the setup.

## Goal prompt

```text
Complete Formula Student BPP Assignment 1 in this repository. Work independently for up to 12 hours, but do not pad the work to consume the time. Follow AGENTS.md and the user's assignment brief exactly.

At the start of every pass, re-read the assignment brief and all relevant competition/reference files in the repository, then read notes/STATE.md. Treat official rules and the assignment as controlling. Never assume facts from earlier context.

Hard constraints:
1. Q1: Generate as many viable ideas as evidence supports (minimum 3 only if 3 genuinely pass). Each idea is approximately 100 words and states the exact component/technology already used on the team's current car, the problem it solves, and who pays.
2. Every idea must directly use a component/technology proven to be on the actual current car, exactly as it exists. No modification, redesign, hypothetical component, or dependency on changing the component.
3. Cite the exact repository path and section proving current-car use, and the exact official rule/section proving BPP eligibility. A resume, prior BPP example, generic Formula Student practice, or old car is not proof.
4. Q2 selects exactly ONE Q1 idea and contains exactly four slides, in this order: Problem; Solution; Current options / competition analysis; Market scope.
5. Submit one PDF only, with Q1 first followed by those four slides. No extra Q2 slides.

Research method:
- Inventory all components and technologies documented on the current car; record source paths, sections, dates, and confidence.
- Generate at least 30 raw ideas across sectors. Apply all hard gates before scoring.
- Score only survivors from 0–10 on customer pain, willingness to pay, differentiation, feasibility, cost/accessibility, and market potential. Explain the scoring and evidence.
- Research the top five viable survivors where evidence exists: real competitors and substitutes, published prices, target buyers, and TAM/SAM/SOM with transparent arithmetic.
- Estimate unit cost, selling price, gross margin, and startup cost using disclosed inputs. Mark estimates and assumptions clearly.
- Challenge each finalist as a sceptical BPP judge. Identify the weakest claim and verify, repair, or remove it.
- Do not invent facts, numbers, sources, customer interviews, demand, tests, or component fit. Separate facts, estimates, assumptions, hypotheses, and open questions.
- If the official rulebook or authoritative current-car component inventory is absent, stop the affected gate, document the exact missing evidence, and do not pretend the concept passed. If fewer than three ideas pass, say so; if none pass, do not force a winner.

Deliverables:
- notes/STATE.md — update after every major milestone with progress, evidence gaps, gate results, scores, rejected ideas, and next task.
- out/assignment1.pdf — one valid PDF, Q1 followed by exactly four Q2 slides.
- out/verify.md — source URLs, rule/component traceability, assumptions, market arithmetic, limitations, and a human verification checklist.

Preserve any valid PDF if a later iteration fails. Verify page/slide order, readability, and PDF integrity before declaring completion. Commit meaningful milestones. After the outputs appear complete, perform a separate adversarial audit from a clean reread. Reopen and verify the assignment, official rules, current-car evidence, sources, Q1, all four Q2 slides, PDF rendering, and verify.md. Independently recalculate market sizing and unit economics. Fix issues, commit, and repeat the audit until it passes or a real evidence/access blocker remains. Completion is a handoff, not final acceptance: report commit SHA, exact artifact links, audit findings and unresolved risks, then wait for the user's requested second inspection by ChatGPT in this conversation. Do not claim ChatGPT has reviewed the artifacts. If blocked, explain precisely what is missing and what evidence is needed.
```

## Before starting
- Confirm the repository is the intended BPP project.
- Ensure Codex has repository read/write access and web research access.
- Add the official current-season rulebook and authoritative current-car component inventory if absent.
- Do not start the goal until the user explicitly approves the 12-hour run.
