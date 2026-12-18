# Cost Curve & Pricing Strategy

## Packaging Decision

**Leader:** AI shortlist scored against the owner's own rubric, with cited resume evidence and a person reviewing every knockout (no auto-rejection)
**Filler:** Gap-based interview plans and hiring-manager scorecards
**Killer:** Compliance audit pack (NYC Local Law 144 bias-audit summary, audit-ready export of 4 years of AI records, jurisdiction-specific notice templates)
**Killer usage %:** ~25% (estimate: employers hiring in NYC or Illinois, or preparing for an audit)
**Bundle or add-on:** Add-on

**70% rule:** if Killer usage is <70%, it is probably an add-on. At ~25%, the compliance audit pack is an add-on; basic compliance (AI-use notices, audit history, record keeping) stays bundled in every plan. Usage % to be validated in 5-10 small-business owner interviews.

## Cost Model

*Per user = one paying small business on the Starter plan ($89/month), about 500 AI requests/month (≈150 applicants × 3 calls, plus fit checks and re-scoring). Estimates from Claude API list prices (Haiku 5.5: $0.10 / $0.50, Sonnet 5.5: $2 / $10 with $0.10 cache reads, Opus 5.5: $4 / $20 per million input / output tokens), plus ~40% infrastructure overhead on inference. To be replaced with measured token counts.*

### Features → tiers → blended cost

| Feature cluster | Complexity | Model tier | Cost/req | Volume % | Weighted |
|-----------------|------------|------------|----------|----------|----------|
| Resume extraction (titles, licenses, language levels, time-in-role math, negation flags), candidate fit check, evidence-snippet translation, status and notice messages | Simple | Small (Claude Haiku 5.5) | $0.0007 | 65% | $0.00046 |
| Rubric scoring with cited evidence per criterion, rejection-feedback drafts, gap-based interview plans | Medium | Mid (Claude Sonnet 5.5) | $0.016 | 30% | $0.00480 |
| Hard cases: contradictory or ambiguous evidence, form-vs-resume conflicts, candidate "you misread my resume" disputes, explaining a rubric change's effect on scores and bias checks | Complex | Frontier (Claude Opus 5.5) | $0.12 | 5% | $0.00600 |
| **Blended** | | | | **100%** | **≈ $0.011/req** |

Token assumptions per request: Simple 2,500 in / 500 out; Medium 1,500 new + 2,000 cached in / 800 out; Complex 12,000 in / 2,000 out. No model is used for the weighted-score math, knockout routing, adverse-impact report, audit history or notice rules (plain code), and EEO self-identification data never goes to a model.

| Cost Category | Per-User/Month | Notes |
|--------------|----------------|-------|
| Inference (primary model) | $2.40 | Sonnet 5.5: 150 requests × $0.016 (scoring with cited evidence, feedback drafts, interview plans) |
| Inference (cascading/triage) | $0.23 | Haiku 5.5: 325 requests × $0.0007 (extraction, fit check, translations, messages) |
| Inference (frontier escalation) | $3.00 | Opus 5.5: 25 requests × $0.12 (hard cases and disputes only) |
| Infrastructure | $5.00 | Hosting, queues, email/SMS status updates and AI-use notices |
| Data/storage | $1.00 | Resumes, evidence citations, 4-year AI-record retention |
| Human-in-the-loop | $3.00 | Pariter support reviewing candidate disputes and escalations (the employer's own knockout review is their time, not Pariter's cost) |
| Other | $3.00 | Payment processing (~3%) and the vendor-level bias audit spread across customers |
| **Total AI COGS** | **$5.63** | Inference only (≈ 500 requests × $0.011) |
| **Total COGS** | **≈ $17.60** | **Gross margin ≈ 80% at $89/month** (2026 AI-product average ≈ 52%, ICONIQ) |

## Cascading Strategy
<!-- Cheap model → frontier model routing logic -->

**Triage model:** Claude Haiku 5.5, for extraction (titles, licenses, language levels, time in role, negations), the candidate fit check, evidence translation and status/notice messages.
**Frontier model:** Claude Sonnet 5.5 for rubric scoring with cited evidence, feedback drafts and interview plans; Claude Opus 5.5 only as the escalation tier for hard cases.
**Routing rule:** Haiku extracts first. Sonnet scores each rubric criterion using the extracted facts and cites the supporting sentence. Escalate to Opus only when (1) the model's confidence on a criterion is low or evidence conflicts, (2) the form and the resume disagree, (3) a candidate disputes a reading, or (4) the owner changes a rubric and asks for an impact explanation. Deterministic code (not a model) does the score math, knockout routing and bias checks. Every routing tier ships only after passing the golden-dataset accuracy and bias checks.
**Expected cascade ratio:** 65% Haiku / 30% Sonnet / 5% Opus by request volume (blended ≈ $0.011 per request vs ≈ $0.02 with everything on Sonnet).

## Pricing Model

**Current pricing:** None yet (prototype, no customers).
**Proposed AI pricing:** Flat monthly plans priced by active job, with an allowance of AI-scored applicants and a small fee beyond it. Free: 1 active job, ~50 scored applicants/month, knockout review, candidate feedback, audit history. Starter ≈ $89/month (annual): 3 active jobs, ~300 scored applicants/month, fit check, state AI-use notices, scorecards. Growth ≈ $199/month (annual): 10 active jobs, ~1,000 scored applicants, interview plans, integrations (Indeed, LinkedIn, Homebase), bias-audit reports. Overage: a small fee per 100 extra scored applicants. Pause plan when not hiring. Compliance audit pack sold as an add-on (see Packaging Decision). No per-seat pricing and no per-hire fees.
**Model:** hybrid (flat per active job + usage-based overage)

## Stress Tests

| Scenario | Impact on Margin | Response |
|----------|-----------------|----------|
| Inference costs 3x | AI COGS $5.63 → $16.90; total COGS ≈ $28.90; margin 80% → ≈ 68% | Shift more extraction to Haiku and Pariter's own small models, cache resume parsing, re-score only changed criteria, tighten Opus escalation rules |
| Heaviest segment doubles | 1,000 requests/month: AI COGS ≈ $11.30; total COGS ≈ $23.30; margin ≈ 74% before overage | The scored-applicant allowance and per-100 overage fee recover the cost; heavy accounts are nudged to Growth |
| Model provider raises prices 50% | AI COGS ≈ $8.45; total COGS ≈ $20.40; margin ≈ 77% | Kill Switch plan: route to the second provider behind the same interface once it passes the golden-dataset and bias checks; move volume to cheaper tiers meanwhile |

**Evaluator checks (Dec 17, 2026):**
- **Break-even:** ≈880 Starter-equivalent customers only if the $750K is fixed operating cost; part of the $100K inference and hosting line may overlap with per-customer COGS, so classify fixed vs variable before using it. 100 customers at year end is about 11% of break-even.
- **Growth tier risk:** at $0.011 per request, Growth ($199, ~1,000 applicants) falls to ~59% gross margin at 5 requests per applicant and ~32% at 10. Measure cost per applicant in the pilot, consider a lower included allowance, and price overage from measured marginal cost.
- **Free tier:** test a capped free trial against the recurring 50-applicant free tier.
- **Ratio wording:** $89 ÷ $5.63 ≈ 16x is revenue over inference cost, not investment ROI.

## Board One-Pager
<!-- Before/After: Old SaaS revenue vs. AI usage revenue for your product -->

**Before (traditional SaaS):** A small-business ATS at about $89/month with ~$12 of hosting, support and payment costs: ~87% gross margin, but the owner still reads every resume, and nothing protects them on AI-hiring compliance.
**After (AI-enabled):** Same ~$89/month entry price plus overage on high-volume jobs and the compliance audit pack add-on. AI adds ~$5.60/month per customer in inference, for an evidence-cited shortlist, human-reviewed knockouts, candidate feedback and compliance in the box: ~80% gross margin.
**Net margin shift:** About −7 points of gross margin (87% → 80%), still far above the ~52% AI-product average, because 65% of requests run on the small model and only 5% reach the frontier model. Overage and the add-on are expected to recover part of the gap; routing improvements and falling model prices should recover more over time.
