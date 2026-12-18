# Pariter (Latin: "on equal terms"), an explainable, compliant hiring platform and ATS for US small and medium businesses (about 10 to 250 employees), multilingual from the start (English and Spanish first). It replaces black-box resume screening with weighted rubrics that cite the exact supporting sentence from the CV, sends every knockout to a human review queue instead of auto-rejecting, and keeps voluntary EEO data isolated from scoring. US first; Latin American markets come later.

> For US small businesses hiring without a recruiter or legal team, a self-serve, multilingual ATS (English and Spanish first) that scores every candidate in their own language with cited evidence, never auto-rejects, and ships compliance in the box will beat the free AI screening …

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

- **Product:** Pariter (Latin: "on equal terms"), an explainable, compliant hiring platform and ATS for US small and medium businesses (about 10 to 250 employees), multilingual from the start (English and Spanish first). It replaces black-box resume screening with weighted rubrics that cite the exact supporting sentence from the CV, sends every knockout to a human review queue instead of auto-rejecting, and keeps voluntary EEO data isolated from scoring. US first; Latin American markets come later.
- **AI Value Archetype:** Copilot (dominant: AI evaluates, a person decides every rejection and advance), with an Oracle layer (data-integrity signals, salary-band flags, aggregate adverse-impact report).
- **Vulnerability Scores:** _(add: Moat _/5 · Data _/5 · Platform _/5)_
- **Top Risk:** US SMBs buy on price and convenience, so the free or cheap AI screening bundled into Indeed or their scheduling and payroll app may be "good enough", even if it is less explainable and less compliant than Pariter.
- **Confidence:** L
- **Prototype:** https://claude.ai/artifact/4in9GaWifkRMzgaBqPhNky
- **Kill Criteria:** - On a golden set of 200 English and Spanish resumes (v1 starts at 36 cases), evidence citations are correct less than 95% of the time, or Spanish negations are misread more than 2% of the time.…

→ Details: [`01-the-bet/`](01-the-bet/)

---

## The Moat (M2)

**Why this won't get copied in 6 months.**

- **Data Flywheel Score:**
- **Weakest Loop:** Network (1/5)
- **Top Encroachment Threat:** Microsoft, through LinkedIn Hiring Assistant and LinkedIn job matching (secondary: OpenAI Jobs Platform, announced for mid-2026 to match candidates with employers).
- **Encroachment Defense:** Launch opt-in pooling with the first 10 pilot companies, starting with what each small business values immediately (the pooled bias audit and pay benchmarks), and switch on no-ghosting feedback from d…
- **Vendor Portability:** Ready

→ Details: [`02-the-moat/`](02-the-moat/)

---

## The Margin (M3)

**Will this make money or bleed it?**

- **Gross Margin (current):** 87%
- **Gross Margin (AI-adjusted):** 80%
- **Pricing Model:** hybrid (flat per active job + usage-based overage)
- **Pricing Today → Tomorrow:** None yet (prototype, no customers). → Flat monthly plans priced by active job, with an allowance of AI-scored applicants and a small fee beyond it. Free: 1 active job, ~50 scored applicants/month, knockout review, candidate feedback, audit history. Starter ≈ $89/month (annual): 3 active jobs, ~300 scored applicants/month, fit check, state AI-use notices, scorecards. Growth ≈ $199/month (annual): 10 active jobs, ~1,000 scored applicants, interview plans, integrations (Indeed, LinkedIn, Homebase), bias-audit reports. Overage: a small fee per 100 extra scored applicants. Pause plan when not hiring. Compliance audit pack sold as an add-on (see Packaging Decision). No per-seat pricing and no per-hire fees.
- **Total AI COGS / unit:** $5.63
- **Cascading Strategy:** Triage: Claude Haiku 5.5, for extraction (titles, licenses, language levels, time in role, negations), the candidate fit check, evidence translation and status/notice messages.; frontier: Claude Sonnet 5.5 for rubric scoring with cited evidence, feedback drafts and interview plans; Claude Opus 5.5 only as the escalation tier for hard cases.; ratio 65% Haiku / 30% Sonnet / 5% Opus by request volume (blended ≈ $0.011 per request vs ≈ $0.02 with everything on Sonnet).
- **Net Margin Shift:** About −7 points of gross margin (87% → 80%), still far above the ~52% AI-product average, because 65% of requests run on the small model and only 5% reach the frontier model.…
- **Break-even at:**

→ Details: [`03-the-margin/`](03-the-margin/)

---

## The Contract (M4)

**Why users will trust a probabilistic system.**

- **Reliability Target:** 95% of rubric criteria read correctly
- **Golden Dataset:** __ rows, 9 adversarial
- **Confidence UX:** Tiered confidence per rubric criterion: every score cites the resume sentence it came from, uncertain criteria are flagged for the owner to check, and knockouts or low-confidence results always go to the human review que…
- **HITL Architecture:** **Trigger:** Every knockout "Not met" at any confidence · any criterion below 90% confidence · form and resume disagree · candidate disputes a reading · any bulk reject request · every candidate-facing rejection message before it is sent
- **Failure Mode Coverage:** *What failure mode did your partner find that you missed?*

→ Details: [`04-the-contract/`](04-the-contract/)

---

## The Guardrails (M5)

**What breaks when this scales, and what compounds.**

- **Compounding System:** | Loop | Input | Output | Compounds? | Status | |------|-------|--------|-----------|--------| | Recursive Learning | Owner corrections ("Wrong reading", "Missed evidence", "Wrong date math") and candidate disputes, veri…
- **Governance Posture:** All AI features in Pariter for US employers: resume extraction, evidence-cited rubric scoring, knockout routing to human review, the candidate fit check, rejection-feedback drafts, interview plans and evidence translatio…
- **Autonomy Boundaries:** Reading resumes and extracting facts with cited evidence, auto. Scoring rubric criteria with citations (shortlist ranking stays provisional until reviewed), auto. Answering a candidate fit check before they apply, auto.…
- **Escalation Triggers:** (1) Any knockout "Not met", at any confidence. (2) Any rubric criterion scored below 90% confidence. (3) Application form and resume disagree on a knockout field.…
- **Audit Cadence:** Real-time, Citation check on every score, hallucination and latency monitors (Datadog, PagerDuty) (Pariter on-call engineer).…
- **Shadow AI Audit (user-side):** 6 workarounds found · 3 build · 2 partner · 1 ignore + monitor build candidates · adjacent spend about $67/month per owner in adjacent spend (approximate list prices for ChatGPT Plus, Zapier and a scheduling tool)
- **Agent Boundaries:** - Extraction agent (Haiku), can read resumes and extract facts with citations; cannot score, see EEO data or contact candidates. Approval: release gates, PM.…
- **Regulatory Exposure:** Title VII, ADA and ADEA (EEOC disparate-impact rules) · NYC Local Law 144 (automated employment decision tools: bias audit + notice) · Illinois HB 3773 (AI in employment, in force Jan 1, 2026) · California FEHA automated…

→ Details: [`05-the-guardrails/`](05-the-guardrails/)

---

## The Pitch (M6)

**How you get this funded, shipped, and adopted.**

- **Horizon 1 (Now):** **Evidence-cited shortlist + knockout review queue live with 10 design partners** (Bet, Contract) · **Turn on correction capture**: four correction buttons, candidate "you misread my resume" link, weekly verification by the quality team (fixes the broken Recursive Learning loop) (Guardrails, Moat) · **Indeed and Gmail applicant import** (Shadow AI audit: partner, replaces the Zapier auto-reject recipe) (Moat)
- **Horizon 2 (Next):** **Paid conversion: Starter plan + compliance audit pack add-on** (Margin) · **Weekly retraining from verified corrections** (Recursive Learning becomes active) (Moat, Contract) · **Rubric-to-job-post drafting with protected-proxy wording check** (Shadow AI audit: build; red-team finding #1) (Guardrails)
- **Horizon 3 (Bet):** **Opt-in Network loop**: pooled bias audit and requirement benchmarks across customers (Network 1/5 → 3/5) (Moat) · **Latin America pilot**: Spanish-first localization for Mexico with local data-protection rules (Bet, Horizon 2 market)
- **Board Narrative:** Small businesses are about to be held accountable for the AI they use to hire, and the free screening bundled into job boards can't show its work; Pariter is the hiring copilot that cites the evidence for every score, never auto-rejects, ships compliance in the box, and gets bett…
- **Ask:** $750K for 12 months: $400K engineering (2 FTE), $150K quality and compliance (1 quality reviewer, employment counsel, independent bias audit), $100K go-to-market (10 design partners → first 100 paying customers), $100K inference, eval tooli…
- **Key Strategic Change:**

→ Details: [`06-the-pitch/`](06-the-pitch/)
