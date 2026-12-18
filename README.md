# Pariter: AI Product Strategy

> Pariter (Latin: "on equal terms") is an explainable, compliant hiring platform for US small businesses (about 10 to 250 employees). Every AI score cites the resume sentence behind it, no candidate is auto-rejected, compliance comes in the box, and it gets sharper every time an owner corrects it. Multilingual from the start (English and Spanish first); US first, Latin America later.

**Final presentation:** [`final-presentation.html`](final-presentation.html) · **Prototype:** [Pariter Knockout Review](https://claude.ai/artifact/4in9GaWifkRMzgaBqPhNky) · *All product data is synthetic; figures are planning estimates.*

---

## Strategy at a Glance

| Component | Module | Status | Key Artifact |
|-----------|--------|--------|-------------|
| **The Bet** | M1 | [x] | `01-the-bet/` |
| **The Moat** | M2 | [x] | `02-the-moat/` |
| **The Margin** | M3 | [x] | `03-the-margin/` |
| **The Contract** | M4 | [x] | `04-the-contract/` |
| **The Guardrails** | M5 | [x] | `05-the-guardrails/` |
| **The Pitch** | M6 | [x] | `06-the-pitch/` |

---

## The Bet (M1)

**What we're building, for whom, why now.**

- **Product:** Pariter, an explainable, compliant hiring platform and ATS for US small businesses (about 10 to 250 employees), multilingual from the start (English and Spanish first). Evidence-cited rubric scoring, no auto-rejection, compliance in the box. US first; Latin America later.
- **AI Value Archetype:** Copilot (with an Oracle layer for data-integrity and adverse-impact signals)
- **Vulnerability Scores:** Moat 2/5 · Data 2/5 · Platform 2/5 (6/15, Critical)
- **Top Risk:** Free or cheap AI screening bundled into Indeed or SMB scheduling and payroll apps (Homebase) may be "good enough" for price-sensitive small businesses.
- **Confidence:** L for a broad "fair ATS" bet; M if narrowed to the first ICP: US employers with about 30–150 employees, recurring hiring and English/Spanish applicant pools, one vertical chosen after discovery. Independent AI Bet Evaluator: strategy 3.0/5, commercial readiness 2/5, Conditional GO to a 90-day validation.
- **Prototype:** [Pariter Knockout Review](https://claude.ai/artifact/4in9GaWifkRMzgaBqPhNky)
- **Kill Criteria:** Evidence citations under 95% correct (or Spanish negations misread over 2%) on 200 English and Spanish resumes; over 30% of rubric outcomes overridden by pilot customers; no scored shortlist within 30 minutes of sign-up; unexplained adverse impact below the four-fifths ratio; fewer than 3 of 10 design partners paying within 90 days.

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

- **Gross Margin (current):** ~87% for a traditional small-business ATS at $89/month (about $12 of hosting, support and payment costs, no AI)
- **Gross Margin (AI-adjusted):** ~80% at $89/month Starter (≈$17.60 total cost per customer, of which ≈$5.63 is inference); stress tests: inference 3x → ~68%, heaviest users double → ~74%, provider +50% → ~77%
- **Pricing Model:** Hybrid. Flat monthly plans per active job (Free · Starter ~$89 · Growth ~$199) with an allowance of AI-scored applicants and overage beyond it; pause plan; compliance audit pack as an add-on (Killer, ~25% usage). No per-seat or per-hire fees.
- **Cascading Strategy:** Haiku 5.5 extracts (65% of requests), Sonnet 5.5 scores with citations (30%), Opus 5.5 only for hard cases and disputes (5%): ≈$0.011 per request vs ≈$0.02 all-Sonnet. Score math, routing and bias checks run in plain code.
- **Break-even at:** Unit level from the first paying customer (≈$71 gross profit per Starter customer per month; revenue ÷ inference ≈16x). Company level ≈880 Starter-equivalent customers (≈$0.94M ARR) if the $750K is fixed operating cost; 100 customers at year end is about 11% of that, so the round funds validation, not profitability.

→ Details: [`03-the-margin/`](03-the-margin/)

---

## The Contract (M4)

**Why users will trust a probabilistic system.**

- **Reliability Target:** 95% of rubric criteria read correctly (alert <92%, or <92% in either language), <0.5% fabricated evidence (auto-rollback >1%), p95 <3s fit check / <60s full scoring, drift <0.5% per 4 weeks plus a monthly four-fifths bias check.
- **Golden Dataset:** 36 rows, 9 adversarial (ordered P0–P3; the 10 P0 cases block release)
- **Confidence UX:** Tiered confidence per rubric criterion, with the cited resume sentence on every score. >90%: shown with evidence; 50–90%: "Needs your check"; <50%: not scored, sent to human review. The AI never rejects a candidate.
- **HITL Architecture:** Every knockout, low-confidence criterion, form/resume conflict, candidate dispute and rejection message goes to a human. The owner reviews with a written reason; Pariter's quality team handles disputes. Only verified reading errors feed the gold set and retraining, never hire/reject decisions.
- **Failure Mode Coverage:** Negation and date-math misreads, fabricated evidence, form/resume conflicts, prompt injection, protected-attribute and proxy bias, employer and candidate misuse (P0–P1 golden rows). Simulated senior HR red-team: rubric legality, accommodation path, rubber-stamped review, small-sample bias stats, human-edit bias, re-applicants.

→ Details: [`04-the-contract/`](04-the-contract/)

---

## The Guardrails (M5)

**What breaks when this scales — and what compounds.**

- **Compounding System:** 4 loops mapped, 3 that compound. Recursive Learning (verified reading corrections → golden set → weekly retraining) is **broken** today and is the fix plan; Cross-Domain Transfer and Network Intelligence are **missing**; Compliance Knowledge is **active** but only scales. Freeze test: "Maybe", so fixing the correction loop comes first.
- **Governance Posture:** One-page policy for all AI features (EU AI Act framing: high risk). 3 decisions auto, 4 need human approval, 1 never auto (rejecting a candidate or using protected data). 10 measurable escalation triggers; audits from real-time to quarterly, each with a named owner. Target: Level 3, governance as GTM (the compliance audit pack is a paid add-on).
- **Shadow AI Status:** 6 user-side workarounds found, 6 triaged (3 build · 2 partner · 1 ignore); ≈$67/month adjacent spend per owner; dominant signal: capability gap. Pre-launch hypotheses, to validate with pilots.
- **Agent Boundaries:** Four agents (extraction, scoring, escalation reviewer, candidate fit check). All draft or read only: none can reject a candidate, send a message, change a rubric or see EEO data. Allow-listed tools, session-only memory, no shared memory across employers, and a stop-the-chain rule when a citation check fails.
- **Regulatory Exposure:** EEOC rules (Title VII, ADA, ADEA), NYC Local Law 144, Illinois HB 3773, California FEHA automated-decision rules, Colorado SB26-189 (from January 2027), fair-chance and state privacy laws, Anthropic Usage Policy (hiring = high-risk use). EU AI Act not applicable while US-only; high-risk if expanded to the EU.

→ Details: [`05-the-guardrails/`](05-the-guardrails/)

---

## The Pitch (M6)

**How you get this funded, shipped, and adopted.**

- **Horizon 1 (Now, 0–4 weeks):** Evidence-cited shortlist and knockout review live with 10 design partners; correction capture turned on (fixes the broken learning loop); simple applicant import; cost and productivity instrumentation; candidate rights and accommodation controls.
- **Horizon 2 (Next, 1–3 months):** Paid conversion with the audit pack add-on (kill: fewer than 3 of 10 paying at day 90); weekly retraining from verified corrections (kill: corrections per 100 candidates down less than 15% at week 10); candidate fit check rollout (kill: under 50% engagement at week 8); provider portability drill. A 90-day decision matrix governs further spend.
- **Horizon 3 (Bet, 3–6 months):** Opt-in network loop (pooled bias audit and requirement benchmarks); Latin America exploration in Mexico only after US evidence. Deferred: standalone job-post drafting, broad ATS replacement.
- **Board Narrative:** Small businesses are about to be held accountable for the AI they use to hire, and the free screening bundled into job boards can't show its work; Pariter is the hiring copilot that cites the evidence for every score, never auto-rejects, ships compliance in the box, and gets better every time an owner corrects it.
- **Key Metric (North Star):** Owner corrections per 100 candidates, falling release over release with no accuracy drop in either language (proof the system compounds), alongside ≥40% net screening effort saved and ≥3 of 10 design partners paying by day 90. **Ask:** $750K, 12-month planning envelope, Q1 cash approved separately; illustrative terms $3–5M pre-money (working case $4.25M pre / $5M post), low confidence.

- **Key Strategic Change:** From a bilingual ATS for small businesses hiring Spanish-speaking talent to explainable, compliant AI screening for all US small businesses: languages became localization, not the moat; the moat is the decision and compliance record plus a verified correction loop.

→ Details: [`06-the-pitch/`](06-the-pitch/)
