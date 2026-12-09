# My AI Product Strategy

> A living strategy built across 6 sessions. Each module adds one component. By Module 6, this repo IS your strategy — version-controlled, board-ready, portable.

---

## Strategy at a Glance

| Component | Module | Status | Key Artifact |
|-----------|--------|--------|-------------|
| **The Bet** | M1 | [x] | `01-the-bet/` |
| **The Moat** | M2 | [x] | `02-the-moat/` |
| **The Margin** | M3 | [ ] | `03-the-margin/` |
| **The Contract** | M4 | [ ] | `04-the-contract/` |
| **The Guardrails** | M5 | [ ] | `05-the-guardrails/` |
| **The Pitch** | M6 | [ ] | `06-the-pitch/` |

---

## The Bet (M1)

**What we're building, for whom, why now.**

- **Product:** Pariter, a bilingual (English/Spanish) hiring platform and ATS for US small businesses hiring Spanish-speaking and bilingual talent. Evidence-cited rubric scoring, no auto-rejection, compliance in the box. US first; Latin America later.
- **AI Value Archetype:** Copilot (with an Oracle layer for data-integrity and adverse-impact signals)
- **Vulnerability Scores:** Moat 2/5 · Data 2/5 · Platform 2/5 (6/15, Critical)
- **Top Risk:** Free or cheap AI screening bundled into Indeed or SMB scheduling and payroll apps (Homebase) may be "good enough" for price-sensitive small businesses.
- **Confidence:** L for a broad "fair ATS" bet; M if narrowed to US SMBs filling bilingual, resume-based roles with a compliance-in-the-box offer
- **Prototype:** [Pariter Knockout Review](https://claude.ai/artifact/4in9GaWifkRMzgaBqPhNky)
- **Kill Criteria:** Evidence citations under 95% correct (or Spanish negations misread over 2%) on 200 bilingual resumes; over 30% of rubric outcomes overridden by pilot customers; no scored shortlist within 30 minutes of sign-up; unexplained adverse impact below the four-fifths ratio; fewer than 3 of 10 design partners paying within 90 days.

→ Details: [`01-the-bet/`](01-the-bet/)

---

## The Moat (M2)

**Why this won't get copied in 6 months.**

- **Data Flywheel Score:** 7/20 today (Correction 2 · Preference 2 · Domain Context 2 · Network 1), about 14/20 at target
- **Weakest Loop:** Network (1/5). Fix: opt-in pooling with the first 10 pilot companies (pooled bias audit, pay and channel benchmarks), plus no-ghosting candidate feedback from day one to grow a consented, local qualified-candidate pool.
- **Competitive Position:** Axes: *reach into small businesses* (low to high) × *decision transparency and compliance* (black-box to cited evidence, human review and audit trail). LinkedIn and Indeed: high reach, low transparency for small employers. Homebase: high small-business reach through scheduling and payroll, low transparency. Workstream: deep in hourly hiring, medium transparency. Greenhouse and Ashby: high transparency, built for mid-size and larger recruiting teams. Pariter: highest transparency and compliance for small businesses, lowest reach today, so the strategy is to integrate with the reach players (pull applicants from Indeed and LinkedIn, send hires to Homebase) rather than fight them.
- **Encroachment Defense:** Against the most dangerous attack (LinkedIn copying rubric screening and question banks and pitching its one-billion-member pool): Pariter's buyer has no recruiter or Recruiter seat; Pariter owns the employer's decision and compliance record (cited evidence, reasons for every knockout decision, state AI-use notices, bias audit, four years of records), which a rubric import can't move; its candidate pool is local, active and consented; it retrains immediately on verified resume-reading errors with 30-day check-ins instead of waiting 90 days; and it wins on price and effort (free tier, scored shortlist within 30 minutes).
- **Vendor Portability:** Partial. The rubric logic, evidence citations, golden dataset, audit history and Pariter's own extraction models are vendor-independent; the large language model sits behind one interface and can be swapped only after passing the same golden-dataset and bias release gates.

→ Details: [`02-the-moat/`](02-the-moat/)

---

## The Margin (M3)

**Will this make money or bleed it?**

- **Gross Margin (current):**
- **Gross Margin (AI-adjusted):**
- **Pricing Model:**
- **Cascading Strategy:**
- **Break-even at:**

→ Details: [`03-the-margin/`](03-the-margin/)

---

## The Contract (M4)

**Why users will trust a probabilistic system.**

- **Reliability Target:**
- **Golden Dataset:** __ rows, __ adversarial
- **Confidence UX:** [approach]
- **HITL Architecture:**
- **Failure Mode Coverage:**

→ Details: [`04-the-contract/`](04-the-contract/)

---

## The Guardrails (M5)

**What breaks when this scales — and what compounds.**

- **Compounding System:** [describe feedback loops]
- **Governance Posture:** [approach]
- **Shadow AI Status:** __ tools found, __ triaged
- **Agent Boundaries:**
- **Regulatory Exposure:**

→ Details: [`05-the-guardrails/`](05-the-guardrails/)

---

## The Pitch (M6)

**How you get this funded, shipped, and adopted.**

- **Horizon 1 (Now):**
- **Horizon 2 (Next):**
- **Horizon 3 (Bet):**
- **Board Narrative:** [1-sentence thesis]
- **Key Metric:**

→ Details: [`06-the-pitch/`](06-the-pitch/)
