# Kill Switch Audit

**Product:** Pariter, an explainable, compliant hiring platform and ATS for US small businesses.
**Primary AI provider:** Anthropic (Claude) · **Integration depth:** Thin wrapper · **Time to switch providers today:** 3-4 weeks (no golden dataset or second provider tested yet) · **Target:** under 48 hours this quarter
**Auto-assessment (course tool):** Medium-high risk

## Vendor Dependency Assessment

| Dimension | Current State | Risk Level | 48-Hour Action |
|-----------|--------------|------------|---------------|
| **Provider** | Single provider: Anthropic (Claude) does rubric scoring, evidence citation, the candidate fit check and feedback drafts. No second provider has been tested. | H | Pick a second provider (another frontier model or an open-weight model) and confirm it meets Anthropic-equivalent terms for a high-risk hiring use: human oversight, AI disclosure, no training on customer data. |
| **Abstraction** | Thin wrapper: prompts and output formats are written for Claude and called close to the product code. The rubric logic, cited-evidence format and audit history are already Pariter's own and provider-independent. | M | Move every model call behind one internal interface (no provider SDK in product code) and record the model and prompt version on every score in the audit history. |
| **Routing** | None: every task (resume extraction, scoring, fit check, feedback drafts) goes to the same model. | M | Split tasks by difficulty: cheap model tier for extraction (negations, language levels, licenses, time in role); frontier model only for evidence reasoning and feedback drafts. |
| **Eval** | None yet: no golden dataset, so a new model can't be proven safe for hiring before it ships. This is the real blocker to switching in 48 hours. | H | Golden dataset v1: 36 English and Spanish cases (10 release-blocking, see `04-the-contract/golden-dataset.md`), growing to 200+ resumes with the correct citations, negations and language levels, plus an automated accuracy check (citations 95% or better) and the four-fifths bias check as release gates. |

## Portability Score
<!-- Ready / Partial / Locked -->
**Partial.** Pariter's core assets (rubric logic, cited-evidence format, audit history, compliance records and, later, its own extraction models and golden dataset) don't depend on any AI vendor. What's locked today is the thin wrapper and the missing eval: without a golden dataset, swapping models in a hiring product would mean shipping unproven scores. Path to **Ready**: this week the interface, this month the golden dataset run against a second provider, this quarter routing plus a full failover drill under 48 hours.

## If Anthropic doubles pricing tomorrow:
<!-- What's your 48-hour response? -->
**What breaks:** cost per scored applicant doubles, because every application gets several model calls (one per rubric criterion, plus evidence citations, the fit check and feedback drafts). The free tier and per-job pricing break first; paid plans absorb it in the short term.

**48-hour response:**
1. Send extraction work (negations, language levels, licenses, time in role) to a cheaper model tier, keeping the frontier model only for evidence reasoning and feedback.
2. Cache parsed resumes and re-score only criteria that changed, instead of re-running whole applications.
3. Cap free-tier volume temporarily; no price change for paying customers in the first 48 hours.
4. Start the switch to the second provider, shipping only once it passes the golden-dataset accuracy and bias checks (which is why the eval set is the first priority).

## If Anthropic ships a competing product:
<!-- What's defensible that they can't replicate? -->
A model provider can ship "AI resume screening"; it is unlikely to become a small business's hiring system of record. What's defensible:
- **The employer's decision and compliance record:** evidence cited for every score, a written reason for every knockout decision, state AI-use notices, the vendor-level bias audit and four years of AI-related records. That history lives in Pariter and grows every month.
- **Proprietary data:** the golden dataset, verified corrections (including candidates correcting their own record), 90-day quality-of-hire outcomes and Pariter's own extraction models.
- **The candidate side:** fit checks and no-ghosting feedback that build a local, consented pool of qualified candidates.
- **Small-business workflow and integrations:** job-board intake (Indeed, LinkedIn), hand-off to scheduling and payroll (Homebase), self-serve setup in under 30 minutes.

**ToS risk (related):** hiring is already a high-risk use under Anthropic's Usage Policy, which requires human oversight and AI disclosure; Pariter is built around both. If terms tighten further, switch to the second provider behind the same interface after it passes the same checks, run in assist mode meanwhile (evidence highlighting only, people score) so no customer is cut off, and review the new terms and customer contracts with counsel the same week.

## Three Actions
- **This week:** put every model call behind one internal interface (no provider SDK in product code); record model and prompt version on every score.
- **This month:** grow golden dataset v1 (36 cases today) toward 200+ English and Spanish resumes with automated accuracy and bias checks, and run it against a second provider.
- **This quarter:** multi-provider routing, Pariter-owned extraction models trained on verified corrections, and a full failover drill to the second provider in under 48 hours.
