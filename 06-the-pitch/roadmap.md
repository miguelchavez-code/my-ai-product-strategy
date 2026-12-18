# Three-Horizon Roadmap & Board Pitch

*Horizons use the course's AI-compressed timeframes (H1 0–4 weeks, H2 1–3 months, H3 3–6 months). Every initiative links to a strategy component. Audience for the pitch: external board / investors (defensibility and economics under stress).*

## Roadmap

### Horizon 1 — Ship (0–4 weeks)
*Quick wins. Ship with existing capabilities.*

| Initiative | Metric | Confidence |
|-----------|--------|-----------|
| **Evidence-cited shortlist + knockout review queue live with 10 design partners** (Bet, Contract) | 8 of 10 owners get a cited shortlist within 30 minutes of sign-up; P0 golden cases 10/10 before every release | H |
| **Turn on correction capture**: four correction buttons, candidate "you misread my resume" link, weekly verification by the quality team (fixes the broken Recursive Learning loop) (Guardrails, Moat) | ≥25 verified corrections per week; under 7 days from correction to golden set | H |
| **Indeed and Gmail applicant import** (Shadow AI audit: partner, replaces the Zapier auto-reject recipe) (Moat) | ≥70% of pilot applicants arrive through import | M |

### Horizon 2 — Validate (1–3 months)
*Bets. Each one has a kill line.*

| Initiative | Metric | Confidence |
|-----------|--------|-----------|
| **Paid conversion: Starter plan + compliance audit pack add-on** (Margin) | ≥3 of 10 design partners paying by day 90; ≥80% gross margin on measured token counts. **Kill:** fewer than 3 paying at day 90 → stop self-serve SMB and test selling through payroll and HR partners instead | M |
| **Weekly retraining from verified corrections** (Recursive Learning becomes active) (Moat, Contract) | Owner corrections per 100 candidates down 30% by week 10, with no accuracy drop in either language. **Kill:** down less than 15% at week 10, or owners override more than 30% of outcomes → stop retraining and move to rules plus retrieved examples | M |
| **Rubric-to-job-post drafting with protected-proxy wording check** (Shadow AI audit: build; red-team finding #1) (Guardrails) | Used on ≥50% of new jobs; zero proxy-wording knockouts published. **Kill:** used on fewer than 20% of new jobs at week 8 → drop it and keep only the rubric check | M |

### Horizon 3 — Explore (3–6 months)
*Small investment, scary on purpose.*

| Initiative | Metric | Confidence |
|-----------|--------|-----------|
| **Opt-in Network loop**: pooled bias audit and requirement benchmarks across customers (Network 1/5 → 3/5) (Moat) | ≥60% of customers opt in; first benchmark published on 30+ jobs per role family | L |
| **Latin America pilot**: Spanish-first localization for Mexico with local data-protection rules (Bet, Horizon 2 market) | 3 Mexican small businesses hiring through Pariter with the same release gates | L |

### Board metrics (six AI metrics)

| Metric | Pariter target | Source |
|--------|----------------|--------|
| Hallucination rate | <0.5% of cited evidence (code checks every quote exists in the resume) | M4 Reliability Contract |
| Drift velocity | <0.5% per 4 weeks, plus monthly four-fifths bias check | M4 |
| Confidence distribution | ≥75% of criteria scored above 0.9; the rest go to "Needs your check" | M4 Confidence UX |
| HITL rate | Knockouts always 100% human; low-confidence share trending down release over release | M4, M5 |
| Inference ROI | ≈16x ($89 revenue per ≈$5.63 inference per Starter customer) | M3 |
| Eval regression | 100% caught pre-deploy: P0 10/10 gate, shadow testing, gradual rollout | M4 |

## Board Pitch

**Thesis (1 sentence):** Small businesses are about to be held accountable for the AI they use to hire, and the free screening bundled into job boards can't show its work; Pariter is the hiring copilot that cites the evidence for every score, never auto-rejects, ships compliance in the box, and gets better every time an owner corrects it.

**The case:**
1. **Why now:** AI screening is becoming the default inside the tools small businesses already use (Indeed, Homebase, LinkedIn), while AI-in-hiring rules now reach small employers (NYC Local Law 144, Illinois HB 3773 since January 2026, California's automated-decision rules, Colorado from January 2027). And model costs are finally low enough (≈$0.011 per request) to serve a $89/month customer at ~80% margin.
2. **What's defensible:** Not the model. Three things that compound with use: the employer's decision and compliance record (cited evidence, a written reason for every knockout, four years of AI records), a verified English and Spanish resume-reading dataset (36 golden cases today, growing to 200+, fed by owner and candidate corrections), and the trust UX that makes owners and auditors comfortable. We integrate with the reach players instead of fighting them. Honest scorecard: Moat 2 · Data 2 · Platform 2 today, so the H1 and H2 work is how the moat gets built.
3. **The economics:** $89/month Starter, ≈$17.60 total cost per customer (≈$5.63 inference) → ~80% gross margin vs ~87% for a traditional ATS. Stress tested: inference 3x → ~68%; provider +50% → ~77%. 65% of requests run on the small model. Break-even ≈880 Starter-equivalent customers (≈$0.94M ARR) on this plan.

**The risks:**
1. **Trust / failure modes:** A misread resume becomes a wrongful rejection. Controls: no auto-rejection, a cited sentence on every score, a 36-case golden set with 10 release-blocking cases, a 95% accuracy target, and automatic rollback if fabricated evidence exceeds 1%.
2. **Scale / governance:** Owners rubber-stamp the review queue, bias statistics break at small volumes, or an owner writes an unlawful rubric. Controls: rubber-stamp flags, pooled bias audits on final (post-human) decisions, a rubric check for protected-proxy wording, a one-page governance policy with named owners, and employment counsel before launch.
3. **Competitive:** Indeed, Homebase or LinkedIn bundle "good enough" free screening. Response: integrate with them for reach (import applicants, send hires to payroll), win on proof and compliance, offer a free tier, and stop if fewer than 3 of 10 design partners pay within 90 days.

**The ask:** $750K for 12 months: $400K engineering (2 FTE), $150K quality and compliance (1 quality reviewer, employment counsel, independent bias audit), $100K go-to-market (10 design partners → first 100 paying customers), $100K inference, eval tooling and hosting. Hard review at month 3 against the H2 kill lines: ≥3 of 10 partners paying, owner overrides ≤30%, corrections per 100 candidates falling.

**Opening line to say first:** "When AI helps a 40-person business turn down a candidate, more and more states expect that business to be able to explain why. The free tools they use today can't."

## M1 Baseline vs. Now
*Your 3-sentence AI strategy from Module 1 vs. what you'd say now:*

**M1 baseline:** A bilingual (English/Spanish) ATS for US small businesses hiring Spanish-speaking talent, where AI scores cite resume evidence and knockouts go to human review instead of auto-rejection. It beats the free screening bundled into job boards by being explainable and compliant. US first, Latin America later.

**Now:** We're betting that explainable, compliant AI screening wins US small businesses as AI-hiring rules reach them, with a moat in the decision and compliance record plus a verified correction loop (broken today; fixing it is H1), priced as hybrid per-active-job plans at ~80% margin with the compliance pack as a paid add-on. Trust is enforced by a 36-case golden set, a 95% reliability contract and no auto-rejection; governance is a one-page high-risk policy with named owners. Languages are localization (English and Spanish first), not the moat, and every bet has a kill line: fewer than 3 of 10 partners paying at day 90 and we stop.
