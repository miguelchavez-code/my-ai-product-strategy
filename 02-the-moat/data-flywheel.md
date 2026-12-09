# Data Flywheel Map

> Score each loop 1-5. Your weakest loop is where competitors attack first.
> The four loops below are the M2 starting point - adapt if your product has 2 or 6 loops instead of 4.

## Flywheel Loops

**Product:** Pariter, an explainable, compliant hiring platform and ATS for US small businesses. Every AI score cites its resume evidence, no candidate is auto-rejected, and every candidate gets a fit check before applying and feedback after a decision. Multilingual by design (each country's main language), starting with English and Spanish; language support is localization, not a flywheel loop. Scores reflect today's prototype (no customers yet).

| Loop | What It Measures | Score 1 | Score 5 | Score |
|------|------------------|---------|---------|-------|
| **Correction** | Do users fix AI outputs? Is that signal captured and reused? | No capture | Automated retraining | 2/5 |
| **Preference** | Does the product learn individual / team preferences over time? | Stateless | Deep personalization | 2/5 |
| **Domain Context** | Does usage in one area improve quality in adjacent areas? | Siloed | Cross-domain transfer | 2/5 |
| **Network** | Does each new user / team make the product better for everyone? | Isolated | Strong network effects | 1/5 |

### Recommended areas by loop

| Loop | Recommended areas | Score today | What you capture today | How it compounds | Target |
|------|-------------------|-------------|------------------------|------------------|--------|
| **Correction** | Quality of hire, resume-reading corrections, candidate corrections | 2/5 | Written reason for every override, scorecards, audit history. No post-hire tracking; corrections are not reused. | 90-day hire outcomes (still employed, rated well) linked to rubric scores. Candidates can flag "you misread my resume" as verified corrections. Retrain resume reading on verified errors only, with accuracy and bias release gates. | 4/5 |
| **Preference** | Company rubrics, interview question bank | 2/5 | Rubric weights and knockout rules saved per job. | Role templates that start from the company's last rubric, weight suggestions from its best hires, and a question bank ranked by how well each question separates strong from weak candidates. Owner approves every change. | 3-4/5 |
| **Domain Context** | Skills and credentials map, compliance rules engine, pre-apply fit check | 2/5 | Resume reading built for one role type; a few state rules coded. | Every resume teaches Pariter more job titles, licenses and certificates and how they relate, so new roles and industries inherit it; the fit check reuses the same map. Each new customer location adds its notice and retention rules. | 3-4/5 |
| **Network** | Pooled bias audit, pay and channel benchmarks, qualified-candidate pool, no-ghosting feedback | 1/5 | Nothing yet (no customers). | Opt-in pooling of anonymized outcomes makes the bias audit meaningful and powers pay and best-job-board benchmarks by role and city. Candidates who get fair feedback opt into a qualified-candidate pool for other local employers. No individual records shared; groups under 5 hidden. | 3/5 |

### Correction Loop - 2/5
**What you capture today:** Every knockout override requires a written reason; every decision is logged with name and time in the audit history; hiring-manager scorecards record ratings per competency. The signal is captured, but nothing feeds it back into scoring, and nothing tracks what happens after a hire.
**How it compounds:**
- **Quality of hire:** record whether each hire is still employed and rated well at 90 days, and link it back to their rubric scores, so Pariter learns which criteria actually predict success per role (reviewed for bias before any rubric change).
- **Candidate corrections:** after a fit check or a decision, candidates can flag "you misread my resume" (for example, "I do have a DELE C1, page 2"), giving verified corrections from the people who know the facts best.
- **Retraining pipeline:** retrain only on verifiable resume-reading errors (wrong cited sentence, misread negation, wrong license, language level or time in role), never on hire/reject decisions, which carry recruiter bias. Capture, label check, add to the golden dataset, scheduled retraining of Pariter-owned extraction models plus retrieved corrected examples and versioned rubric rules, release gates (citation accuracy of 95% or better, no accuracy drop for any language, four-fifths bias check), background testing on live applications, gradual rollout, every score tagged with its model version.

### Preference Loop - 2/5
**What you capture today:** Each company's rubric weights and knockout rules are saved per job. Pariter does not yet learn from the team's decisions.
**How it compounds:** Role templates that start from the company's last adjusted rubric; weight suggestions based on which hires got the best scorecards; an interview question bank that ranks questions by how well they separate strong from weak candidates, per role; remembered pay ranges by city. Suggestions only: the owner confirms every change, and each change is versioned in the audit history.

### Domain Context Loop - 2/5
**What you capture today:** Resume reading (titles, certificates, time-in-role math, negations) is built for one role family, customer support. A few state AI-hiring rules are coded in.
**How it compounds:**
- **Skills and credentials map:** every resume teaches Pariter more job titles, licenses and certificates (CDL, HVAC certification, CNA, notary, food handler, language certificates) and how they relate, so hiring a technician improves hiring a dispatcher or a coordinator.
- **Pre-apply fit check:** candidates see which requirements they appear to meet, with evidence, before applying. It reuses the same map and always lets them apply anyway (it informs, never blocks).
- **Compliance rules engine:** each new customer location adds that jurisdiction's notice, retention and audit rules, which every other customer in that location then inherits.
- **Languages:** handled as localization packs, so a new country's main language reuses the same structure.

### Network Loop - 1/5
**What you capture today:** Nothing yet: no customers, so no cross-customer learning.
**How it compounds:**
- **Pooled bias audit:** opt-in, anonymized outcomes from many small businesses make fairness checks statistically meaningful, something no single small business can do alone. Includes how many candidates drop out after the fit check, so self-exclusion is monitored too.
- **Benchmarks:** typical pay ranges, requirements, time to hire and which job boards actually produce hires, by role and city.
- **Qualified-candidate pool:** candidates who were qualified but not chosen, and who received fair feedback, can opt in to be considered by other local Pariter employers: a two-sided network effect.
- **No-ghosting feedback:** every applicant gets a status update within a set time (for example, 10 business days); rejection feedback covers only job-related rubric criteria with evidence and a constructive next step, in the candidate's language, approved by a person before it is sent. This trust drives the opt-ins the network depends on.
- **Guardrails:** opt-in only, no individual records shared across customers, groups under 5 hidden, EEO self-identification never used for training, feedback never mentions protected characteristics or compares candidates.

**Total Flywheel Score: 7/20** (about 14/20 at target)
**Weakest Loop:** Network (1/5)
**Fix for weakest loop:** Launch opt-in pooling with the first 10 pilot companies, starting with what each small business values immediately (the pooled bias audit and pay benchmarks), and switch on no-ghosting feedback from day one so candidates trust Pariter enough to opt into the qualified-candidate pool that makes every new employer's hiring easier.

---

## Encroachment Threat Assessment

### 1. Platform Encroachment
**Attacker:** Microsoft, through LinkedIn Hiring Assistant and LinkedIn job matching (secondary: OpenAI Jobs Platform, announced for mid-2026 to match candidates with employers).
**Vector:** LinkedIn already screens and shortlists candidates with AI in English, Spanish and other languages, and Premium already shows job seekers how well they match a posting. The attack is pushing both down to small businesses as a free or bundled feature of LinkedIn job posts: AI shortlist for the employer, fit check for the candidate. OpenAI could do the same through ChatGPT, where candidates already ask "am I a fit for this job?".
**Time-to-threat:** 6-12 months for LinkedIn (the features exist; they need packaging for small businesses); 12-18 months for OpenAI (platform still early).
**% of value at risk:** ~40%. AI screening and the candidate fit check are exposed. Not exposed: evaluation against the employer's own rubric with cited evidence, human review of every knockout, no-ghosting feedback, and compliance (AI-use notices by state, audit history, bias audit), which platforms have little reason to build for small employers. Many of Pariter's candidates (front desk, technicians, support) are also not active on LinkedIn.

### 2. Vertical Competitor
**Attacker:** Workstream (AI-native hiring, onboarding and payroll platform for hourly workers; $118M raised).
**Vector:** Built deeper in one niche, hourly hiring (restaurants first), and now expanding into retail, healthcare and hospitality. Its voice AI answers applicant calls 24/7 in English, Spanish, Canadian French and Chinese.
**Data they have that Pariter doesn't:** 70M+ applicants through the platform, with outcome data from application to first paycheck (who shows up, who stays, which compliance rules trip operators up). That is exactly the quality-of-hire signal Pariter's Correction loop still needs.
**Time-to-threat:** 12-18 months for Pariter's beachhead (resume-based office and service roles); already present for hourly roles, which Pariter avoids.
**% of value at risk:** ~30%. Overlap grows if Workstream moves from hourly volume hiring into front-desk, coordinator and support roles. Pariter's defense: evidence-cited resume evaluation, human-reviewed knockouts, candidate feedback, and compliance depth.

### 3. Adjacent Expansion
**Attacker:** Homebase (scheduling, time tracking, payroll and hiring for small businesses).
**Vector:** Adds AI screening as "one more thing" inside the app the owner already opens every day. Its Hiring Assistant screens applicants, and Homebase Assistant (October 2026) also screens candidates, covers shifts and flags timecard errors.
**Distribution advantage:** 150,000+ small-business customers already paying for scheduling and payroll; new hires flow straight into the schedule and payroll, so switching away means leaving the whole system.
**Time-to-threat:** Now to 6 months. The capability exists; the risk is Homebase extending it beyond hourly roles.
**% of value at risk:** ~35% of target customers who already run Homebase. Pariter's defense: integrate with Homebase (send hires into its scheduling and payroll) rather than compete on it, and win on evaluation quality, candidate feedback and compliance, which a scheduling app treats as a side feature.

---

## 90-Day Encroachment Plan

*Your partner played the Big Tech attacker. What was their plan to kill you?*

> "I'm Head of Product at LinkedIn. Here's my 90-day plan to steal your users."

**Attacker:** LinkedIn (Microsoft), Head of Product

**Attack vector (target the weakest loop):** Network (1/5). Pariter's Network loop *hopes* to build an opt-in candidate pool, benchmarks and skills data; LinkedIn already owns them on day one with one billion members. Secondary hit on Correction: Pariter waits 90 days for hire outcomes, while LinkedIn sees job changes and tenure on profiles in real time.

**Weeks 1-4 - what they ship:** Expand LinkedIn's AI Hiring Assistant with rubric-based screening and question banks, free for every LinkedIn Recruiter seat. Pariter's rubric templates and question ranking are features LinkedIn can copy in a sprint.

**Weeks 5-8 - how they poach users:** Pitch Pariter's customers: "Why build a candidate pool with opt-in data when we already have one billion members, pay benchmarks and skills data on day one?" Offer a one-click import of their Pariter rubrics.

**Weeks 9-12 - why users don't come back:** Recruiters already live in LinkedIn every day. Once screening, outreach and the candidate pool are in one place, a separate screening tool is a second login with a smaller pool.

**Your defense:**
1. **Pariter's buyer is not a LinkedIn Recruiter user.** The target is the small-business owner or office manager with no recruiter and no Recruiter seat, hiring front-desk, support, technician and coordinator roles where many applicants are not active on LinkedIn and apply through Indeed, referrals, walk-ins or the careers page. A free feature inside a paid recruiter seat doesn't reach them.
2. **Own the decision record, not the candidate pool.** LinkedIn can copy the rubric format; what it doesn't keep for a small employer is the system of record: evidence cited for every score, a written reason for every knockout decision, AI-use notices by state, a vendor-level bias audit and four years of AI-related records. That history stays in Pariter and grows every month, so leaving means losing the employer's compliance trail. A one-click rubric import moves the template, not the record.
3. **Make the candidate pool different, not bigger.** Pariter's pool is local, active and consented: candidates who applied, got a fair fit check and real feedback, and opted in for other local employers. That is a warmer pool than passive profiles, and it exists only because no candidate is ghosted.
4. **Close the Correction gap the attacker exposed.** Don't wait 90 days for every signal: retrain immediately on verified resume-reading errors (including candidates correcting their own record), add 30-day hiring-manager check-ins, and use 90-day outcomes as the slower, richer signal. Profiles show a job change; only the employer knows whether the hire worked out against its own rubric.
5. **Integrate instead of competing on reach.** Pull applicants from LinkedIn job posts (and Indeed) into Pariter, so LinkedIn becomes a source of candidates, not the place where decisions are made.
6. **Win on price and effort.** A free tier or per-job pricing and under 30 minutes from sign-up to a scored shortlist, against a paid recruiter seat built for professional recruiters.

**What changes in the strategy after this exercise:** move the candidate pool and pooled bias audit earlier (first 10 pilot companies), add 30-day check-ins to the Correction loop, and position Pariter as the employer's decision and compliance record rather than a sourcing tool.
