# Three-Axis Vulnerability Diagnostic

## Product
<!-- Name the product you're diagnosing. Real product at your company — not a hypothetical. -->

**Product:** Pariter (Latin: "on equal terms"), an explainable, compliant hiring platform and ATS for US small and medium businesses (about 10 to 250 employees), multilingual from the start (English and Spanish first). It replaces black-box resume screening with weighted rubrics that cite the exact supporting sentence from the CV, sends every knockout to a human review queue instead of auto-rejecting, and keeps voluntary EEO data isolated from scoring. US first; Latin American markets come later.
**Your Role:** Founder and product lead

---

## Scores

### Contextual Moat — 2/5
*Workflow depth × switching cost. Would users leave in a weekend if a competitor showed up?*

**Score rationale:** Yes, most SMBs could leave in a weekend today. They hire in bursts, run few open roles, and many use the free applicant tracking that comes with Indeed or with their scheduling and payroll app. All-in-one tools like Homebase bundle hiring with scheduling and payroll, which is a deeper workflow than a standalone ATS. Pariter's moat is potential, not actual: the audit history and compliance records an SMB has to keep, and rubric templates tuned to its roles, only become sticky after months of use.

**Named attacker (from partner challenge):** Homebase (all-in-one hiring, scheduling and payroll for US small businesses, with a free plan and an AI Hiring Assistant that screens applicants): https://joinhomebase.com/hiring/

---

### Data Advantage — 2/5
*Proprietary signal that compounds with usage. What do you see that OpenAI doesn't?*

**Score rationale:** What Pariter can see that OpenAI doesn't: recruiter decisions on borderline candidates (every knockout override and its written reason), hiring-manager scorecards tied back to rubric criteria, and multilingual evidence, starting with Spanish-language CVs, Spanish negations ("no tengo experiencia en…") and language-level claims checked against the CV. That only compounds if pooled across customers with consent and anonymization, because each SMB produces little data on its own. Today the dataset is zero, while job boards see millions of applications and their outcomes.

**Named attacker (from partner challenge):** Indeed Smart Screening (scores and summarizes applicants against the employer's criteria, inside the job board where most US SMBs already post): https://www.indeed.com/employers/smart-screening

---

### Platform Exposure — 2/5
*Encroachment risk × pivot speed. If Apple/Google/OpenAI ships your hero feature native — then what?*

**Score rationale:** The encroachment comes from hiring platforms, not from Apple or OpenAI. AI screening is already being bundled where SMBs post and manage jobs: Indeed Smart Screening, Homebase's Hiring Assistant, and Workstream's Spanish-language voice screening for hourly roles. "Explainable AI with human review" is also marketed by Greenhouse, Ashby and Workday. Pivot speed is in Pariter's favor on one thing: a small team can ship evidence-cited multilingual scoring plus compliance for US AI-in-hiring rules (NYC Local Law 144, Illinois HB 3773, California's FEHA rules on automated decision systems, Colorado SB26-189 from January 2027) faster than a job board or a scheduling app will.

**Named attacker (from partner challenge):** Workstream (hourly hiring platform with AI voice screening in English and Spanish): https://www.workstream.us/

---

## Top Vulnerability
<!-- One line: what's the single biggest strategic risk? -->
US SMBs buy on price and convenience, so the free or cheap AI screening bundled into Indeed or their scheduling and payroll app may be "good enough", even if it is less explainable and less compliant than Pariter.

**Update after the independent AI Bet Evaluator review (Dec 17, 2026):** Indeed Smart Screening already scores applicants against employer criteria with supporting summaries and human review, and doesn't auto-reject. So "black box vs explainable" and human decision authority alone are not unique. Pariter has to win on demonstrated productivity, exact sentence-level evidence, validated English and Spanish accuracy, candidate corrections and a reliable employer decision record, and prove it with side-by-side tests.

## Confidence Level
<!-- H / M / L — how confident are you in this bet after the diagnostic? -->
**L** for a broad "fair ATS" bet; **M** if narrowed to US SMBs filling resume-based roles (customer support, healthcare front office, insurance and property management offices, field-service coordinators) with a clear "compliance in the box" offer: AI-use notices, audit trail, record retention and a vendor-level bias audit, with no legal team needed.
