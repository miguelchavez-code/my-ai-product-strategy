# The Prototype Bet

## What I Built
<!-- One sentence: what does this prototype demonstrate? -->
A clickable multilingual hiring app (English and Spanish first) for US small businesses where every AI score shows its weight, the cited resume sentence and the math, no candidate is ever auto-rejected (knockouts go to a human review queue that requires a written reason), and the owner can manage the whole pipeline: ranked table and drag-and-drop board with search, filters and bulk actions; a candidate panel with a gap-driven interview plan and a hiring-manager scorecard; jobs with approval steps and an editable rubric that re-scores everyone; and a compliance view with AI-use notices by state, an adverse-impact check that hides groups under 5, and a full audit history. The whole interface, including the resume evidence, switches between English and Spanish, with the original-language quote kept for the audit trail. Updated for M2 to M5: every requirement shows a confidence level (Confident / Needs your check / Not enough evidence) and the model version; owners correct readings with four buttons that feed the learning loop; short or copy-pasted rejection reasons are blocked as rubber-stamping; new rubric wording is checked for protected-proxy terms; a Candidate view shows the pre-apply fit check, the owner-approved feedback message, a dispute form and an accommodation or human-only review request; and the compliance view adds the learning-loop metrics, release gates, candidate requests and the governance policy's "who decides what". The demo's sample data now shows two technology-company roles (a backend developer and an IT help desk technician), with candidate names reflecting the US population; the build prompt below is the original first screen.

## Tool Used
<!-- v0 / Cursor / Lovable / other -->
Other: Claude (hand-built HTML prototype, published as a Claude artifact)

## Prototype Link
<!-- Paste the shareable URL -->
https://claude.ai/artifact/4in9GaWifkRMzgaBqPhNky

## AI Value Archetype
<!-- Automator / Copilot / Oracle / Creator / Orchestrator -->
Copilot (dominant: AI evaluates, a person decides every rejection and advance), with an Oracle layer (data-integrity signals, salary-band flags, aggregate adverse-impact report).

## The Bet in One Sentence
<!-- What you're building, for whom, why now -->
For US small businesses hiring without a recruiter or legal team, a self-serve, multilingual ATS (English and Spanish first) that scores every candidate in their own language with cited evidence, never auto-rejects, and ships compliance in the box will beat the free AI screening bundled into job boards and scheduling apps, now that state AI-in-hiring laws (NYC, Illinois, California, and Colorado from 2027) apply to small employers too.

## Kill Criteria
<!-- When would you stop? What evidence would kill this bet? -->
- On a golden set of 200 English and Spanish resumes (v1 starts at 36 cases), evidence citations are correct less than 95% of the time, or Spanish negations are misread more than 2% of the time.
- In a pilot with 10 US SMB design partners, hiring owners override more than 30% of rubric outcomes (the scoring is not trusted).
- An SMB owner cannot post a role and get the first scored, cited shortlist within 30 minutes of signing up without help (self-serve fails).
- Pooled across customers, the adverse-impact report shows a selection-rate ratio below 0.8 (four-fifths rule) for any group with 5 or more applicants that the rubric cannot explain by job-related criteria.
- Fewer than 3 of 10 design partners convert to paid within 90 days, because the screening bundled into Indeed, Homebase or their current tool is "good enough".

---

### Build prompt used for the demo screen

> Build me a web app prototype for an AI Copilot product called Pariter.
>
> Who: owner or office manager at a 40-person US company (no recruiter on staff) hiring two bilingual (English/Spanish) customer support reps, one in Austin and one remote in the US. Core task: review candidates the AI could not clear on mandatory requirements, without ever auto-rejecting them. First screen: a "Knockout, needs review" queue of 6 candidates, each showing location, application language (ES/EN), failed requirement (e.g., English B2 or Spanish C1, or 2 years in customer support) and overall weighted score. AI moment: clicking a candidate → AI shows each rubric criterion with its weight, score and the exact sentence cited from the resume (in the original Spanish or English, with translation), flags a negation like "no tengo experiencia formal en soporte", shows the weighted formula, and a data-integrity flag if the form and resume disagree. Output: Confirm rejection / Override and advance buttons, with a required reason field and an audit-history entry showing who decided and when.
>
> Clean UI. Dark theme. One page. No login. Language toggle EN / ES.

_All candidates and data in the demo are synthetic._
