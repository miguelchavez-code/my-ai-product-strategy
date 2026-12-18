# Compounding System Design

## Feedback Loops

| Loop | Input | Output | Compounds? | Status |
|------|-------|--------|-----------|--------|
| Recursive Learning | Owner corrections ("Wrong reading", "Missed evidence", "Wrong date math") and candidate disputes, verified against the resume | New golden-set rows and weekly retraining of the resume-reading models | Y | broken |
| Cross-Domain Transfer | Verified reading patterns from one job family and language (e.g. restaurant shift leads, English) | Better reading for new job families and Spanish resumes from day one: shared skills taxonomy, negation and date rules | Y | missing |
| Network Intelligence | Anonymized, opt-in results across small businesses: requirement pass rates, pooled bias audits, candidates who join a shared pool | Benchmarks (e.g. "80% of similar roles don't require a degree"), a pooled bias audit that works at small volumes, and a candidate pool | Y | missing |
| Compliance Knowledge | State and city AI-hiring rules, notice templates, audit records | AI-use notices, self-ID forms and the audit pack (scales, but the AI does not get smarter) | N | active |

**Broken loop identified by partner:** Recursive Learning: owner and candidate corrections are recorded but never verified or sent back to the golden set, so the AI repeats the same misreadings
**Fix plan:** (1) Ship the four correction buttons and the candidate "you misread my resume" link. (2) Pariter quality team verifies corrections weekly against the resume. (3) Verified errors become golden-set rows; retraining runs weekly. (4) Release gates unchanged: P0 10/10, citations ≥95% accurate, no drop in any language, four-fifths check. Owner: PM, Miguel Chavez. Metrics: verified corrections per week, under 7 days from correction to golden set, owner corrections per 100 candidates falling each release.

## Context Connectivity
<!-- How does knowledge flow across teams and domains? Where does it silo? -->

**How knowledge flows:** Owner reviews and corrections → quality team → golden set → release gates → scores. Candidate disputes → quality team → golden set. Bias results → owner compliance dashboard and the monthly audit.

**Where it silos:** Whether a hire worked out (30- and 90-day results) stays with the owner or in payroll tools like Homebase, so Pariter never learns which requirements predict a good hire. Support conversations about confusing rubrics never reach the rubric templates. Spanish-specific reading errors stay in support tickets. Red-team HR findings (#37 to #41) are not yet in the golden set. Each business's rubric stays private, so nothing is learned across customers without the opt-in Network loop.

## Governance Policy

<!-- Governance Policy, Pariter v0.1 (US small-business hiring platform) -->

**Scope:** All AI features in Pariter for US employers: resume extraction, evidence-cited rubric scoring, knockout routing to human review, the candidate fit check, rejection-feedback drafts, interview plans and evidence translation (English and Spanish). Also covers the retraining pipeline, model releases, and AI-generated compliance outputs (state AI-use notices, adverse-impact reports, audit pack). Excludes: Final hiring decisions and offers (made by the employer, not by Pariter AI) · payroll, scheduling and onboarding in integrated tools (e.g. Homebase) · Latin America markets (separate policy before the Horizon 2 launch) · Pariter internal productivity tools (covered by the Shadow AI audit).

**Autonomy boundaries:** Reading resumes and extracting facts with cited evidence, auto. Scoring rubric criteria with citations (shortlist ranking stays provisional until reviewed), auto. Answering a candidate fit check before they apply, auto. Moving a candidate to the shortlist or inviting to interview, human approval required. Sending rejection feedback to a candidate, human approval required. Publishing a job rubric or changing knockout criteria, human approval required. Shipping a retrained or new model to production, human approval required. Rejecting a candidate, or using protected attributes or EEO self-ID data in any score, never auto.

**Escalation triggers:** (1) Any knockout "Not met", at any confidence. (2) Any rubric criterion scored below 90% confidence. (3) Application form and resume disagree on a knockout field. (4) A cited quote is not found word for word in the resume (score blocked). (5) Candidate disputes a reading, or requests an accommodation or human-only review. (6) Bulk-reject request, or a rubric containing protected-proxy wording (e.g. "native speaker", age, "no gaps"). (7) Review flagged as rubber-stamped: under 10 seconds per candidate, a reason under 5 words, or the same reason repeated. (8) Monthly four-fifths ratio below 0.8 for any group with enough data. (9) Hidden text or prompt-injection pattern detected in a resume. (10) Unsupported language or unreadable scan.

**Audit cadence:** Real-time, Citation check on every score, hallucination and latency monitors (Datadog, PagerDuty) (Pariter on-call engineer). Weekly, Golden-set eval (P0 10/10), verified corrections, rubber-stamp flags, candidate disputes (PM: Miguel Chavez). Monthly, Four-fifths adverse-impact check on final decisions after human edits (pooled, groups under 5 masked) (Compliance lead). Quarterly, Rubric-legality review, new state and city AI-hiring rules, red-team of new features; annual independent bias audit (NYC LL144) (Compliance lead + PM: Miguel Chavez).

**Regulatory exposure (EU AI Act / other):** Title VII, ADA and ADEA (EEOC disparate-impact rules) · NYC Local Law 144 (automated employment decision tools: bias audit + notice) · Illinois HB 3773 (AI in employment, in force Jan 1, 2026) · California FEHA automated-decision rules (4-year record retention) · Colorado SB26-189 (in force Jan 1, 2027) · state and city fair-chance (ban-the-box) laws · CCPA/CPRA and state privacy laws for candidate data · Anthropic Usage Policy (hiring is a high-risk use) · EU AI Act not applicable today (US only); would be high-risk (Annex III, employment) on any EU expansion. Risk tier: high. Controls: No auto-rejection: every knockout reviewed by a human with a written reason · evidence citation on every score · AI-use notice and accommodation / human-review option on every application · EEO self-ID stored separately and never sent to a model · monthly four-fifths monitoring plus annual independent bias audit · 4-year retention of AI records · deletion on request (audit keeps anonymized decision data) · no training on hire/reject decisions or candidate PII beyond verified reading errors · model version tagged on every score · zero-data-retention API settings with the model provider · rubric check for protected-proxy wording.

## Agent Topology

- Extraction agent (Haiku), can read resumes and extract facts with citations; cannot score, see EEO data or contact candidates. Approval: release gates, PM.
- Scoring agent (Sonnet), can score rubric criteria with citations and draft feedback and interview plans; cannot reject, send messages or change rubrics. Approval: employer reviews every knockout and message.
- Escalation reviewer (Opus), can re-read hard cases and explain conflicts; cannot make or record decisions. Approval: employer or Pariter quality team.
- Fit-check assistant (candidate-facing), can compare a candidate's resume to the job's requirements; cannot promise an outcome, accept unverified claims or see other candidates. Approval: PM, guardrails tested in the golden set.
- Governance knobs for all agents: tools are allow-listed (read resume, read rubric, write a draft score; no email, no status change); memory is session-only per application, with no memory shared across employers; the chain runs extraction → scoring → escalation, and stops and routes to a human if a citation check fails or extraction confidence is low. Chain owner: PM.

## Shadow AI Audit

*User-side audit (what small-business owners build with AI around hiring today). Pre-launch: sourced from forum threads, Zapier recipes and discovery interviews, to be validated with the first 10 pilot companies. Columns follow the course mapping: Tool = workaround, Owner = signal source, Risk Level = frequency, Decision = build / partner / ignore.*

| Tool (workaround) | Owner (signal source) | Signal | Risk Level (frequency) | Adjacent spend | Decision |
|------|-------|--------|-----------|------|----------|
| Owners paste applicant resumes into ChatGPT to summarize and rank them | Forum/Reddit | Capability gap | H | $20/mo | build |
| Owners paste Indeed AI match results into ChatGPT for a second opinion before rejecting | User interview | Trust gap | M | $0/mo | build |
| Zapier recipe: new applicant email → OpenAI score → Google Sheet → automatic rejection email | Zapier/Make | Workflow gap | M | $20/mo | partner |
| Owners use ChatGPT to write job posts and Spanish versions of them | Social media | Capability gap | H | $0/mo | build |
| AI scheduling assistants (e.g. Calendly) book interviews after the owner picks candidates | Sales call | Workflow gap | M | $12/mo | partner |
| AI notetakers record interviews; owners paste the summary into their hiring notes | User interview | Capability gap | L | $15/mo | ignore |

**Total tools found:** 6 workarounds (dominant signal: capability gap, 3 of 6)
**Tools after triage:** 3 build · 2 partner · 1 ignore + monitor
**Estimated hidden spend:** about $67/month per owner in adjacent spend (approximate list prices for ChatGPT Plus, Zapier and a scheduling tool)

**Build:** (1) Resume summarizing and ranking: Pariter's core evidence-cited shortlist, already in H1. (2) Second-opinion checks on Indeed match scores: a trust gap, answered by cited evidence on every score and human-reviewed knockouts (M4), not a new feature. (3) Job posts and Spanish versions: rubric-to-job-post drafting, deferred after the evaluator review; the protected-proxy wording check on rubrics ships regardless.

**Partner:** (1) Zapier and email-to-score recipes: official Indeed, LinkedIn and Gmail applicant import plus a Zapier trigger that sends candidates into Pariter's review queue. Never an auto-rejection step. (2) Interview scheduling: Calendly and Homebase integrations triggered when the owner moves a candidate to interview.

**Ignore + monitor:** AI interview notetakers: recording interviews raises consent and recording-law risk in several states, and it is not core to Pariter. Monitor: if more than 20% of pilot owners mention it, revisit as a partner integration that maps summaries to the scorecard with consent built in.

**Roadmap brief:** The top build candidate (ranking resumes in ChatGPT) is already Pariter's core shortlist, so H1 ships it with cited evidence. The riskiest workaround is the Zapier auto-rejection recipe: partner on the import, never the auto-reject. Re-run each quarter with pilot support tickets (search "ChatGPT", "Zapier", "Indeed").
