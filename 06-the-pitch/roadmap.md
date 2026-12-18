# Three-Horizon Roadmap & Board Pitch

*Horizons use the course's AI-compressed timeframes (H1 0–4 weeks, H2 1–3 months, H3 3–6 months). Every initiative links to a strategy component. Audience for the pitch: external board / investors (defensibility and economics under stress). Revised after the independent AI Bet Evaluator review (strategy 3.0/5, commercial readiness 2/5, verdict: Conditional GO to a 90-day validation).*

## Roadmap

### Horizon 1 — Ship (0–4 weeks)
*Quick wins. Ship with existing capabilities.*

| Initiative | Metric | Confidence |
|-----------|--------|-----------|
| **Evidence-cited shortlist + knockout review queue live with 10 design partners** (Bet, Contract) | 8 of 10 owners get a cited shortlist within 30 minutes of sign-up; P0 golden cases 10/10 before every release | H |
| **Turn on correction capture**: four correction buttons, candidate "you misread my resume" link, weekly verification by the quality team (fixes the broken Recursive Learning loop) (Guardrails, Moat) | ≥25 verified corrections per week; under 7 days from correction to golden set | H |
| **Simple applicant import** (Indeed, Gmail; Shadow AI audit: partner, replaces the Zapier auto-reject recipe) (Bet, Moat) | ≥70% of pilot applicants arrive through import; deeper partner integrations move to H2 once access and demand are proven | M |
| **Cost and productivity instrumentation** (Margin, Bet) | Cost per completed evaluation and all reviewer time measured from the first pilot, against a no-Pariter screening baseline | H |
| **Candidate rights and accommodation controls** (Guardrails, Contract) | Every dispute, accommodation and human-only review request routed to a named person; applicable notices in place before live use | H |

### Horizon 2 — Validate (1–3 months)
*Bets. Each one has a kill line.*

| Initiative | Metric | Confidence |
|-----------|--------|-----------|
| **Paid conversion: Starter plan + compliance audit pack add-on** (Margin) | ≥3 of 10 design partners paying by day 90; ≥80% gross margin on measured token counts. **Kill:** fewer than 3 paying at day 90 → stop self-serve SMB and test selling through payroll and HR partners instead | M |
| **Weekly retraining from verified corrections** (Recursive Learning becomes active) (Moat, Contract) | Owner corrections per 100 candidates down 30% by week 10, with no accuracy drop in either language. **Kill:** down less than 15% at week 10, or owners override more than 30% of outcomes → stop retraining and move to rules plus retrieved examples | M |
| **Candidate fit check rollout** (Bet, Contract) | ≥50% of applicants use it, with no drop in qualified-candidate completion. **Kill:** under 50% engagement at week 8 → stop the rollout |  M |
| **Provider portability drill** (Guardrails) | A second provider passes the full release gates within 48 hours. **Kill:** fails by week 8 → rethink the abstraction layer; keep the emergency disable either way | M |

### Horizon 3 — Explore (3–6 months)
*Small investment, scary on purpose.*

| Initiative | Metric | Confidence |
|-----------|--------|-----------|
| **Opt-in Network loop**: pooled bias audit and requirement benchmarks across customers (Network 1/5 → 3/5) (Moat) | ≥60% of customers opt in; first benchmark published on 30+ jobs per role family | L |
| **Latin America exploration (Mexico)** (Bet) | Only after US evidence, with local legal and data-protection review; 3 Mexican small businesses on the same release gates | L |

**Deferred after the evaluator review:** standalone job-post drafting (the rubric wording check stays), broad ATS replacement, integrations without proven demand, and full Mexico deployment.

### 90-day decision matrix

| Day-90 result | Decision |
|---|---|
| ≥5 paid pilots, ≥40% net screening effort saved, release gates pass, sustainable margins | Expand one focused customer segment |
| 3–4 paid pilots, quality gates pass, economics improvable | Continue limited experiments with explicit deadlines |
| Fewer than 3 paid pilots | Stop expanding the self-serve offer; test channel, ICP or pricing |
| Any safety, fairness, data or citation control fails | Suspend the affected deployment and fix before resuming |
| Corrections per 100 candidates down less than 15% by week 10, or quality regresses | Stop scheduled retraining; use validated rules and retrieved examples |

No commercial metric overrides candidate safety, legal controls or a critical test failure.

### After the 90-day validation: options to earn more per customer

Illustrative; chosen with pilot pricing and cost data, not before. Break-even today ≈880 Starter-equivalent customers.

| Option | Assumption | Break-even customers |
|---|---|---|
| 30% of customers on Growth | Growth $199 at ~80% margin → average gross profit ~$98/month | ~640 |
| Starter at $109 | Only if pilots show willingness to pay | ~684 |
| Compliance audit pack add-on | e.g. $29/month at 25% attach → +~$7/month per customer | lowers break-even modestly |
| Lean $500K fixed cost + Growth mix | 1 engineer plus contractors, compliance on demand | ~430 |

### Distribution (the missing component)

First ICP to validate: US employers with about 30–150 employees, recurring hiring, little or no recruiting staff and English/Spanish applicant pools. One vertical is chosen after 20–30 discovery interviews (hospitality, logistics, commercial cleaning and home services are hypotheses). We must prove one repeatable acquisition channel with measured cost, time to activation, and repeat hiring-cycle retention (target ≥70%), because small businesses hire in bursts.

### Board metrics (six AI metrics)

| Metric | Pariter target | Source |
|--------|----------------|--------|
| Hallucination rate | <0.5% of cited evidence (code checks every quote exists in the resume) | M4 Reliability Contract |
| Drift velocity | <0.5% per 4 weeks, plus monthly four-fifths bias check | M4 |
| Confidence distribution | ≥75% of criteria scored above 0.9; the rest go to "Needs your check" | M4 Confidence UX |
| HITL rate | Knockouts always 100% human; low-confidence share trending down release over release | M4, M5 |
| Inference ROI | Revenue ÷ inference ≈16x ($89 per ≈$5.63 per Starter customer; a cost ratio, not investment ROI) | M3 |
| Eval regression | 100% caught pre-deploy: P0 10/10 gate, shadow testing, gradual rollout | M4 |

## Board Pitch

**Thesis (1 sentence):** Small businesses are about to be held accountable for the AI they use to hire, and the screening bundled into job boards doesn't give them sentence-level evidence, validated English and Spanish accuracy or a decision record they can defend; Pariter is the hiring copilot that cites the evidence for every score, never auto-rejects, ships compliance in the box, and gets better every time an owner corrects it.

**The case:**
1. **Why now:** AI screening is becoming the default inside the tools small businesses already use (Indeed, Homebase, LinkedIn), while AI-in-hiring rules now reach small employers (NYC Local Law 144, Illinois HB 3773 since January 2026, California's automated-decision rules, Colorado from January 2027). And model costs are finally low enough (≈$0.011 per request) to serve a $89/month customer at ~80% margin.
2. **What's defensible:** Not the model. Three things that compound with use: the employer's decision and compliance record (cited evidence, a written reason for every knockout, four years of AI records), a verified English and Spanish resume-reading dataset (36 golden cases today, growing to 200+, fed by owner and candidate corrections), and the trust UX that makes owners and auditors comfortable. We integrate with the reach players instead of fighting them. Honest scorecard: Moat 2 · Data 2 · Platform 2 today, so the H1 and H2 work is how the moat gets built.
3. **The economics:** $89/month Starter, ≈$17.60 total cost per customer (≈$5.63 inference) → ~80% gross margin vs ~87% for a traditional ATS. Stress tested: inference 3x → ~68%; provider +50% → ~77%. 65% of requests run on the small model. Break-even ≈880 Starter-equivalent customers (≈$0.94M ARR) if the $750K is fixed operating cost; 100 customers at year end is about 11% of that, so this round funds validation, not profitability. Watch the Growth tier: at 5+ AI requests per applicant its margin falls toward 60%, so cost per applicant is measured from the first pilot.

**The risks:**
1. **Trust / failure modes:** A misread resume becomes a wrongful rejection. Controls: no auto-rejection, a cited sentence on every score, a 36-case golden set with 10 release-blocking cases, a 95% accuracy target, and automatic rollback if fabricated evidence exceeds 1%.
2. **Scale / governance:** Owners rubber-stamp the review queue, bias statistics break at small volumes, or an owner writes an unlawful rubric. Controls: rubber-stamp flags, pooled bias audits on final (post-human) decisions, a rubric check for protected-proxy wording, a one-page governance policy with named owners, and employment counsel before launch.
3. **Competitive:** Indeed, Homebase or LinkedIn bundle "good enough" screening, and Indeed already scores against criteria with summaries and human review, so human decision authority alone is not unique. Superiority claims wait for side-by-side testing. Response: integrate with them for reach (import applicants, send hires to payroll), win on proof and compliance, offer a free tier, and stop if fewer than 3 of 10 design partners pay within 90 days.

**The ask:** $750K for 12 months: $400K engineering (2 FTE), $150K quality and compliance (1 quality reviewer, employment counsel, independent bias audit), $100K go-to-market (10 design partners → first 100 paying customers), $100K inference, eval tooling and hosting. 12-month planning envelope with the first-quarter cash approved separately; spending past month 3 follows the 90-day decision matrix. Illustrative terms if raised externally: $3–5M pre-money range, working case $4.25M pre / $5M post (about 15% for $750K); low confidence, a negotiation scenario rather than a valuation. Hard review at month 3 against the H2 kill lines: ≥3 of 10 partners paying, owner overrides ≤30%, corrections per 100 candidates falling.

**Opening line to say first:** "When AI helps a 40-person business turn down a candidate, more and more states expect that business to be able to explain why. The free tools they use today can't."

## M1 Baseline vs. Now
*Your 3-sentence AI strategy from Module 1 vs. what you'd say now:*

**M1 baseline:** A bilingual (English/Spanish) ATS for US small businesses hiring Spanish-speaking talent, where AI scores cite resume evidence and knockouts go to human review instead of auto-rejection. It beats the free screening bundled into job boards by being explainable and compliant. US first, Latin America later.

**Now:** We're betting that explainable, compliant AI screening wins US small businesses as AI-hiring rules reach them, with a moat in the decision and compliance record plus a verified correction loop (broken today; fixing it is H1), priced as hybrid per-active-job plans at ~80% margin with the compliance pack as a paid add-on. Trust is enforced by a 36-case golden set, a 95% reliability contract and no auto-rejection; governance is a one-page high-risk policy with named owners. Languages are localization (English and Spanish first), not the moat, and every bet has a kill line: fewer than 3 of 10 partners paying at day 90 and we stop.
